# Welcome to oh조 wiki page!  
# 1. 프로젝트 개요  
## 1.1. 프로젝트 개요  
이번 Assignment2의 목적은 linux ubuntu상에서 두 개의 파일을 비교하는 프로그램을 구현하는 것으로, 파일의 정보와 파일의 시간을 받아와 비교하는 main.c 파일을 만드는 것이다. github를 이용하여 각자의 조원이 기능별로 함수 기능을 구현하고, milestone과 issue를 이용하여 개발을 진행한다. 파일에서 가져오는 정보는 4 가지가 있다.  
> 파일의 크기(size)  
> 파일의 블락 수(Blocks)  
> 파일의 수정 날짜(월/일)  
> 파일의 수정 시간(시/분)  

## 1.2. 조원별 역할분담  
* 2017202012 노선영  
> sizecmp() 함수 조사  
> 코드 작성  
> 위키 작성  
* 2017202025 최주언  
> datecmp() 함수 조사  
> filetime() 함수 조사  
> 코드 작성  
> 위키 작성  
* 2017202053 장준혜  
> blockcmp() 함수 조사  
> 코드 작성  
> 위키 작성  
> readme 작성  
* 2017202069 윤상호  
> filestate() 함수 조사  
> timecmp() 함수 조사  
> 코드 작성

# 2. 코드 소개  

## 2.1. main.c  
### 2.1.1 stat()  
* [stat()함수 설명](http://downman.tistory.com/126)  
* [stat()함수 사용법](https://m.blog.naver.com/PostView.nhn?blogId=cosmo1492&logNo=120031086789&proxyReferer=http%3A%2F%2Fwww.google.co.kr%2Furl%3Fsa%3Dt%26rct%3Dj%26q%3D%26esrc%3Ds%26source%3Dweb%26cd%3D5%26ved%3D2ahUKEwiy6fa16dfaAhUS6bwKHQ3XAsQQFjAEegQIABBD%26url%3Dhttp%253A%252F%252Fm.blog.naver.com%252Fcosmo1492%252F120031086789%26usg%3DAOvVaw2WBXywXxxvR0e7j8aWTdid)
### 2.1.2 localtime()  
* time_t값을 활용할 수 있게 가공시켜주는 함수이다.
> #include <time.h>  
> struct tm*localtime(const time_t* timep);   
* struct tm localtime(const time_t timep); 으로 파일의 정보를 timer가 가리키는 변수를 지역 시간 기준으로 구조체로 변환해 그 주소를 반환한다. 이때 const time_ttimep는 time_t형 변수를 가리키는 포인터이다.  
* struct tm*localtime의 구조체는 다음과 같이 구성되어 있습니다.  
> struct tm {  
> int tm_sec; /* seconds /  
> int tm_min; / minutes /  
> int tm_hour; / hours /  
> int tm_mday; / day of the month /  
> int tm_mon; / month /  
> int tm_year; / year /  
> int tm_wday; / day of the week /  
> int tm_yday; / day in the year /  
> int tm_isdst; / daylight saving time */  
> };  
이떄 month의 경우 0부터 시작합니다.(1월이 0월로 나타남)  
* [#include <time.h>라이브러리 안에 들어있는 함수](https://ko.wikipedia.org/wiki/C_%EB%82%A0%EC%A7%9C%EC%99%80_%EC%8B%9C%EA%B0%84_%ED%95%A8%EC%88%98) 

## 2.2. text1 과 text2    
* text1  
> I'm text1  
> Hi how are you?  
* text2  
> My name is text2.  
> Hello everyone  
> Nice weather  
> bye.  
* 바뀐 text2
> My name is text2.  
> Hello everyone  
> Nice weather isnt't it?  
> How about going to lunch together?  
> Good? ok, let's go!  

## 2.3. stat()
* [stat()함수 설명](http://downman.tistory.com/126)  
* [stat()함수 사용법](https://m.blog.naver.com/PostView.nhn?blogId=cosmo1492&logNo=120031086789&proxyReferer=http%3A%2F%2Fwww.google.co.kr%2Furl%3Fsa%3Dt%26rct%3Dj%26q%3D%26esrc%3Ds%26source%3Dweb%26cd%3D5%26ved%3D2ahUKEwiy6fa16dfaAhUS6bwKHQ3XAsQQFjAEegQIABBD%26url%3Dhttp%253A%252F%252Fm.blog.naver.com%252Fcosmo1492%252F120031086789%26usg%3DAOvVaw2WBXywXxxvR0e7j8aWTdid)

## 2.4. localtime()
* time_t값을 활용할 수 있게 가공시켜주는 함수이다.
> #include <time.h>  
> struct tm*localtime(const time_t* timep);   
* struct tm localtime(const time_t timep); 으로 파일의 정보를 timer가 가리키는 변수를 지역 시간 기준으로 구조체로 변환해 그 주소를 반환한다. 이때 const time_ttimep는 time_t형 변수를 가리키는 포인터이다.  
* struct tm*localtime의 구조체는 다음과 같이 구성되어 있습니다.  
> struct tm {  
> int tm_sec; /* seconds /  
> int tm_min; / minutes /  
> int tm_hour; / hours /  
> int tm_mday; / day of the month /  
> int tm_mon; / month /  
> int tm_year; / year /  
> int tm_wday; / day of the week /  
> int tm_yday; / day in the year /  
> int tm_isdst; / daylight saving time */  
> };  
이떄 month의 경우 0부터 시작합니다.(1월이 0월로 나타남)  
* [#include <time.h>라이브러리 안에 들어있는 함수](https://ko.wikipedia.org/wiki/C_%EB%82%A0%EC%A7%9C%EC%99%80_%EC%8B%9C%EA%B0%84_%ED%95%A8%EC%88%98)  

# 3. 실행화면  
* 처음 text1, text2   
![](https://user-images.githubusercontent.com/37688335/39304678-65a28d74-4995-11e8-89c0-126f80d3b255.png)

* text1, 바뀐 text2   
![](https://user-images.githubusercontent.com/37688335/39304732-a0c6bc18-4995-11e8-97cd-0c639672e995.png)

