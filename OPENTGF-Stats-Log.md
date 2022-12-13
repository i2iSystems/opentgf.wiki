## Below is a screenshot of a sample statistics log, and explanations of the relevant lines are added at the bottom.

![image](https://user-images.githubusercontent.com/10669399/207268131-8dd337d4-a795-4a7f-a8f0-8ecdeef53e0d.png)

* 2022-11-22 15:13:09,139 61697 AVRG - CCR             3.74 CCA            3.74
> Average request and response count per second.

* 2022-11-22 15:13:09,139 61697 LAST - CCR             2    CCA            2    PERD    1000 mil, DIFF       0, SKIP       0
> Request and response count in the last second, sending period, difference between request and response count, request count that TGF could not send and skipped.

* 2022-11-22 15:13:09,139 61697 TOTL - CCR           225    CCA          225    DRTN      60 sec, DIFF       0, SKIP       0
> overall request and response count , overall traffic duration in seconds , Total difference and skip count.

* 2022-11-22 15:13:09,139 61697 LAST - SUCC            2    ERR            0    EXPR            0
> Successful, failed, and expired transaction count in last second.

* 2022-11-22 15:13:09,139 61697 TOTL - SUCC          225    ERR            0    EXPR            0
> Overall successful, failed, and expired transaction count.

* 2022-11-22 15:13:09,139 61697 Last Resp Time Stats {avg=    10.00, min= 10, max=    10}
> Average, minimum and maximum response times in  last second.

* 2022-11-22 15:13:09,139 61697 Whol Resp Time Stats {avg=    12.09, min=  9, max=    26}
> Overall average, minimum and maximum response times.

* 2022-11-22 15:13:09,140 61698 Hist Ranges [     10,     30,     40,     50,     70,    100,    200,    500,   1000,   5000]
* 2022-11-22 15:13:09,140 61698 Hist Values [     31,    194,      0,      0,      0,      0,      0,      0,      0,      0,      0]
> distribution of response times. such as total transaction count responsed under ten milliseconds or between ten and thirty milliseconds.