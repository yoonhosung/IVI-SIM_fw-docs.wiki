# HALCOGEN CCS 연동 사용법

1. 참조: [http://www.ti.com/lit/an/spna121b/spna121b.pdf](http://www.ti.com/lit/an/spna121b/spna121b.pdf)
1. 순서
    1. CCS Empty 프로젝트 생성(taget: TMS570LS3137)
    1. HALCOGEN 포르젝트 생성
    1. HALCOGEN 설정, 파일 "C:\ti\Hercules\HALCoGen\v04.07.01\help\TMS570LS31x.chm" 참고
    1. HALCOGEN 코드 생성
    1. CCS 프로젝트 설정에 HALCOGEN에서 생성된 include 설정
    1. 아래와 같이 생성된 코드에 USER CODE 코맨트 사이에 사용자 코드 추가 
```
/* USER CODE BEGIN (x) */

/* USER CODE END */
```