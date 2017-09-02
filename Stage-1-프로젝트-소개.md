## uftrace
[Link](https://github.com/namhyung/uftrace)
 
## 분야 및 한줄정의
C로 작성된 프로그램의 프로파일링 도구

## 사용언어
C

## 사용법

```bash
$ uftrace hello
Hello world
# DURATION    TID     FUNCTION
   1.337 us [26639] | __monstartup();
   0.897 us [26639] | __cxa_atexit();
            [26639] | main() {
   6.696 us [26639] |   puts();
   7.582 us [26639] | } /* main */
```