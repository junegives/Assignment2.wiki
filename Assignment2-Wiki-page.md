## 프로젝트 개요  
이번 Assignment2의 목적은 linux ubuntu상에서 두 개의 파일을 비교하는 프로그램을 구현하는 것으로, 파일의 정보와 파일의 시간을 받아와 비교하는 main.c 파일을 만드는 것이다. github를 이용하여 각자의 조원이 기능별로 함수 기능을 구현하고, milestone과 issue를 이용하여 개발을 진행한다. 파일에서 가져오는 정보는 4 가지가 있다.  
> 파일의 크기(size)  
> 파일의 블락 수(Blocks)  
> 파일의 수정 날짜(월/일)  
> 파일의 수정 시간(시/분)  

## 조원별 역할분담
> 2017202012 노선영  
> 2017202025 최주언  
> 2017202053 장준혜  
> 2017202069 윤상호
## 실행화면
## stat()
## localtime()
### time_t값을 활용할 수 있게 가공시켜주는 함수이다.
> #include <time.h>  
> struct tm*localtime(const time_t* timep);   
struct tm localtime(const time_t timep); 으로 파일의 정보를 timer가 가리키는 변수를 지역 시간 기준으로 구조체로 변환해 그 주소를 반환한다. 이때 const time_ttimep는 time_t형 변수를 가리키는 포인터이다.  
struct tmlocaltime의 구조체는 다음과 같이 구성되어 있습니다.  
struct tm {  
int tm_sec; /* seconds /  
int tm_min; / minutes /  
int tm_hour; / hours /  
int tm_mday; / day of the month /  
int tm_mon; / month /  
int tm_year; / year /  
int tm_wday; / day of the week /  
int tm_yday; / day in the year /  
int tm_isdst; / daylight saving time */  
};  
  
이떄 month의 경우 0부터 시작합니다.(1월이 0월로 나타남)   