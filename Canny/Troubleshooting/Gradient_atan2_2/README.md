Gradient_atan2 에서 이어지는 내용

atan2에 대해서 최적화를 진행하기 전,
벤치 측정 결과는 아래와 같다.

| Stage | Mean (ms) | P50 (ms) | P95 (ms) |
|---|---:|---:|---:|
| Gray | 2.99 | 2.86 | 3.89 |
| Gaussian | 0.85 | 0.82 | 1.18 |
| Sobel | 7.02 | 6.79 | 8.35 |
| Gradient | 10.30 | 10.09 | 11.83 |
| NMS | **3.18** | **3.05** | **4.15** |
| Threshold | **3.21** | **2.90** | **5.14** |
| Hysteresis | 4.22 | 3.89 | 7.28 |
| Cleanup | **0.37** | **0.35** | **0.47** |
| **TOTAL** | **32.15** | **31.56** | **37.44** |

그리고, atan2 를 제거하고 세타를 하드코딩 했을 때는 1.78ms

즉, 정리하자면

theta hardcode Gradient : 1.78 ms
direct quant Gradient   : 6.75 ms
                         ↑ +4.97 ms

기존 NMS                : ~3.18 ms
direct-dir NMS          : ~2.82 ms
                         ↓ -0.36 ms

이다.

코드를 다시 살펴보면서, 
아 당연하게도 지금 원래 NMS에서 하던 branch 작업을
Gradient로 끌어왔으니까 지연이 하드코딩보다 늘을 수 밖에 없겠다라는 생각은 했다

그리고 branch 코드를 살펴보면서,
이loop가하드 코딩에 비해서 4.97ms 나 더 걸리는 이유를 찾아야 했다.

### 1. type 실수 -> unpreditacble latency?

처음에는, Type 실수를 의심했다. 기존 angle 값을 32F로 받고 있었는데,
바꾼 후에는 각도 범위만 값을 가지면 되서 uchar로 바꿔야 했다.

실제 코드를 확인해 본 결과, 
Mat의 실제 저장 타입과 ptr 접근 타입은 일치하고 있었다.

오히려 기존 float angle map과 비교하면
4 byte/pixel → 1 byte/pixel 로 저장량이 줄었으므로,
자료형 변경 자체가 4~5ms의 추가 지연을 발생시켰다고 보기는 어렵다.

따라서 Type 문제는 일단 제외했다.

### 2. Branch 자체가 정말 비싼건가?

명확하게 보이는 건, 세타 하드코딩에 비해서 Branch가 추가되었다는 점
그래서 30분 넘게 코드를 보고 생각하면서
이 Branch가 왜 이렇게 비쌀까를 생각해 봤다.

솔직히 도저히 스스로 정답을 도출해 내기 어려웠다.
그나마 보이는 것은, 앞서 찾았던 이유인 
NMS에서의 Branch를 Gradient로 끌어왔다는 점
근데 NMS에서도 거의 동일한 Branch를 실행했었지만,
Branch 제거 후 

기존 NMS                : ~3.18 ms
direct-dir NMS          : ~2.82 ms
                         ↓ -0.36 ms

밖에 지연 이득이 없었다.

즉,
Gradient에 추가된 약 4.97ms를 단순히
NMS에서 옮겨온 방향 분류 branch의 실행 비용만으로 설명하기는 어렵다.
라는 단서는 얻을 수 있었다.

그리고 NMS와 수정 전 Gradient, 수정 후 Gradient를 비교해 보면서
몇 가지 가설을 세워봤다.

1. NMS에서는 방향 분류 쪽에서 약 0.36ms 정도 차이가 났는데,
   비슷한 역할의 작업을 Gradient 쪽으로 가져온 이후에는
   비용이 훨씬 크게 증가했다.

2. Gradient 내부에서 의미 있는 비교는
   theta hardcode vs direct quantization이라고 생각했다.

2-1. theta hardcode를 low level 관점에서 보면,
     모든 pixel이 거의 동일한 연산 흐름을 가진다.

     -> 그래서 컴파일러 입장에서도 최적화하기 쉬운 형태였을 것 같다.

     반면 direct quantization에서는 gx, gy 값에 따라
     매 pixel마다 branch 결과가 달라진다.

     처음에는 camera view가 계속 움직이고 있으니까
     branch 결과도 꽤 noisy할 것이고,

     -> branch prediction이 자주 실패하는 게 아닐까?

     라고 생각했다.

     근데 다시 생각해보면
     NMS에서도 방향에 따른 branch는 이미 있었는데,
     direct-dir로 바꾼 뒤 얻은 이득은 약 0.36ms 정도였다.

     -> 그러면 branch prediction 하나만으로
     Gradient의 +4.97ms를 설명하는 건 좀 이상하다.

3. 사실상 NMS의 Branch는 견고하다. 그저, 범위를 구하는 것을 옮겼을 뿐
   살펴보면, NMS에서 branch 결과에 따라서 다른 메모리 주소에 접근을 한다
   이러한 패턴은, 컴파일러 최적화기에 어려운 위에서 말한 noisy한 패턴으로 보인다.
   그렇다면, 이런 가설은 어떨까?
   기존 gradient는 충분히 컴파일러 최적화가 가능한 형태였는데
   NMS에서 해당 부분을 가져오면서 최적화가 깨졌고
   NMS는 해당 부분이 빠지더라도 여전히 noisy branch task이기 때문에 큰 영향이 없었다.

   -> 이를 실험하기 위해서 Gradient로 옮긴 분류 부분을 다시 NMS로 옮겨보기로 했다

### 3. Direct Quantization을 다시 NMS로 옮겨봤다.

연산 자체가 비싼 것인지,
Gradient loop 안에 들어갔을 때 유독 느려지는 것인지 확인하기 위해
direct quantization 코드를 그대로 NMS로 옮겨봤다.

기존:

Gradient : 6.75 ms
NMS      : 2.82 ms
합       : 9.57 ms

Quantization을 NMS로 이동:

Gradient : 3.23 ms
NMS      : 6.65 ms
합       : 9.88 ms

결과가 꽤 재미있었다.

Gradient에서는 약 3.52ms가 감소했고,
NMS에서는 약 3.83ms가 증가했다.

즉, direct quantization을 어디에서 실행하느냐와 관계없이
약 3~4ms 정도의 비용이 거의 그대로 따라 이동했다.

처음에는 Branch가 Gradient loop에 들어가면서
기존 loop의 compiler optimization까지 방해한 것이 아닐까 생각했지만,
이번 결과만 보면 그것이 주된 원인일 가능성은 낮아 보인다.

오히려 direct quantization 자체의 비용이
생각보다 크다는 쪽으로 가설을 수정해야 할 것 같다.

많은 생각이 드는데,
- 가장 이해 안되는 지점은 기존 세타 하드코딩 Gradient가 1.x ms 정도의 지연을 기록했는데,
  오히려 동일 코드에 세타를 바꾼 로직까지 NMS로 옮기니까 Gradient가 3.x ms 대의 지연이 나왔다.
- assembly를 까 봐야 하나? 컴파일러 최적화? branch prediction miss가 계속 나니까 prediction을 국소적으로 끌 수 있는 방법이 없나?
  근데 해당 부분만 prediction을 끄면 정말 더 괜찮아 질까?
- 결론적으로 우선,  더 자세히 알아보기 위해서 해당 코드에서 영역을 나눠서 chrono로 측정해보려 한다.
-> 근데, 너무 궁금해서 기존 세타일 때 하드코딩 코드를 재현해봤다.

    Mat angle(
        gray.rows,
        gray.cols,
        CV_32FC1,
        Scalar(0)
    );

    for (int y = 0; y < gray.rows; y++)
    {
        const short* gxRow = gx.ptr<short>(y);
        const short* gyRow = gy.ptr<short>(y);

        float* magRow = magnitude.ptr<float>(y);
       /* uchar* dirRow = direction.ptr(y);*/
        float* angRow = angle.ptr<float>(y);

        for (int x = 0; x < gray.cols; x++)
        {
            float sx = static_cast<float>(gxRow[x]);
            float sy = static_cast<float>(gyRow[x]);

            float mag = sqrt(
                sx * sx +
                sy * sy
            );

            /*float theta = atan2(sy, sx) * 180.0f / CV_PI;*/

            float theta = 156.0f;
            //float ax = abs(sx);
            //float ay = abs(sy);
            //uchar dir;

            //if (ax == 0.0f && ay == 0.0f)
            //{
            //    dir = DIR_0;
            //}
            //else if (ay < TAN_22_5 * ax)
            //{
            //    dir = DIR_0;
            //}
            //else if (ay >= TAN_67_5 * ax)
            //{
            //    dir = DIR_90;
            //}
            //else {
            //    if (sx * sy >= 0.0f)
            //        dir = DIR_45;
            //    else
            //        dir = DIR_135;
            //}

            magRow[x] = mag;
            angRow[x] = theta;
            /*dirRow[x] = dir;*/
        }
    }

   현재, Gradient 최적화 이후 구조는 theta를 구하지 않고 tan 비율로 계산하는 것이 적용되었고 해당 부분은 NMS 부로 빠져 있다.
   즉, 지금 Mat angle을 만드는 거부터, angRow를 만드는 부분 그리고 theta를 하드 코딩해서 magRow에 넣는 부분
   이 모든게 현재 구조에서 추가된 것이다.

   현재 구조의 지연은mean 값 기준,
   Gradient : 3.23 ms

   놀랍게도, theta 하드코딩을 추가 후
   Gradient = 1.90ms
   로 줄어들은 것을 재현할 수 있었다.

   왜 연산량은 늘었는데, 지연이 줄어들은 걸까?

   이를 확인 하기 위해서 angle Mat allocation 이후에 g0 그리고 gradient 마지막에 g1을넣어서 시간을 측정해봤다.
   
   Angle Mat 활성화 -> theta 추가 및 연산량 추가 -> g1 - g0 = 약 1ms
   Angle Mat 주석처리 -> theta 등 제거 -> g1 - g0 = 약 2.7ms
   
   혹시 몰라서 Angle Mat 활성화 -> theta 등 주석처리 -> g1 - g0 = 약 2.7ms

   연산량은 확연히 늘었는데, 지연은 줄었다.
   
   주석 처리 후, 빌드를 번걸아 가면서 해서 캐싱 관련 이슈일까? 
   두 코드를 컴파일러가 대할 때 두번 째 코드에는 오히려 최적화가 적용되는 걸까?

   지연 차이가 많다보니 가장 의심을 한 건 이유는 모르나 SIMD 최적화 적용 여부다.
   그래서 해당 for문 위에

   #pragma loop(no_vector) 를 넣고 명시적으로 simd 최적화를 사용 안한다고 했는데도
   결과는 동일했다.

   #pragma가 안 먹었을 가능성을 생각했는데,

   심지어 아직 release 모드도 아니고 debug 모드고 optimization을 건들지도 않아서 /0d default setting 이었다.

   내 수준에서 이 현상을 이해할 수 있는 유일 한 것이 SIMD 적용 여부였는데 그게 아니었다.
   Assembly를 까봐야 한다..     
