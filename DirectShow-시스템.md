# 다이렉트쇼 솔루션

DirectShow는 이러한 각 과제를 해결하도록 설계되었습니다. 주요 설계 목표는 데이터 전송, 하드웨어 차이 및 동기화의 복잡성에서 응용 프로그램을 격리하여 Windows 플랫폼에서 디지털 미디어 응용 프로그램을 만드는 작업을 단순화하는 것입니다.

비디오 및 오디오 스트리밍에 필요한 처리량을 달성하기 위해 DirectShow는 가능할 때마다 Direct3D 및 DirectSound를 사용합니다. 이러한 기술은 사용자의 사운드 및 그래픽 카드에 데이터를 효율적으로 렌더링합니다. DirectShow는 타임 스탬프 샘플에 미디어 데이터를 캡슐화하여 재생을 동기화합니다. 가능한 다양한 소스, 형식 및 하드웨어 장치를 처리하기 위해 DirectShow는 응용 프로그램이 필터 라고 하는 서로 다른 소프트웨어 구성 요소를 혼합하고 일치시키는 모듈식 아키텍처를 사용합니다 .

DirectShow는 Windows 드라이버 모델(WDM)을 기반으로 하는 캡처 및 조정 장치를 지원하는 필터와 이전 VfW(Windows용 비디오) 캡처 카드를 지원하는 필터와 ACM(오디오 압축 관리자) 및 비디오 압축 관리자용으로 작성된 코덱을 제공합니다. (VCM) 인터페이스.

다음 다이어그램은 응용 프로그램, DirectShow 구성 요소, 그리고 DirectShow가 지원하는 일부 하드웨어 및 소프트웨어 구성 요소 간의 관계를 보여줍니다.

![image](https://user-images.githubusercontent.com/73207889/160604706-13538cad-4157-49f9-9cf5-1826fb8d88d8.png)


https://docs.microsoft.com/ko-kr/windows/win32/api/objbase/ne-objbase-coinit?redirectedfrom=MSDN 