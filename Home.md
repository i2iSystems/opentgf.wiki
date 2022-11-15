# OPENTGF Config Content
> This parameters used to create diameter avp sets
* **originHost** = "diameterclientsite179"
* **originRealm** = "nmr.com"
* **destinationHost** = "ocs01"
* **destinationRealm** = "nmr.com"
* **voiceServiceContextId** = "32260@3gpp.org"
* **smsServiceContextId** = "32274@3gpp.org"
* **dataServiceContextId** = "32251@3gpp.org"
* **sipFormattedNumberUrl** = "ims.mnc510.mcc302.3gppnetwork.org"
* **imsAccessNetworkInformation** = "3GPP-E-UTRAN-FDD;utran-cell-id-3gpp=30250061c6188ee02"
* **imsEventType** = MO
* **ratingGroup** = 100;200;300
* **serviceIdentifier** = 4000
* **sgsnAddress** = 28202
* **useSipFormattedNumbers** = false
* **addSubscriptionImsi** = true

* **persisterThreadCount** = 1        // persistent thread count
* **persisterBatchSize** = 50         // persistent batch size
* **persisterSuccessFilter** = false  
* **warmUpDurationInSeconds** = 0     // Value in number, describes the length of the Warmup duration in SECOND
* **warmUpCustomerCount** = 10        // number of subcsription count required to warmup
* **statsExportPeriodInSeconds** = 1  // print the interval of stats
* **msccLookUpEnabled** = false

> parameters used to simulate network wave
* **traffic.function.wave.length**=0
* **traffic.function.wave.amplitude**=0
* **traffic.slot.length.in.millis**=20

# Table Contents
### In table TGF_CONFIG;
> TGF_CONFIG is the table used to configure traffic details of diameter session
* **tps**: Transaction Per Second
* **thread_cnt**: TGF Thread count value in number
* **update_cnt**: Update count of the session, total ccr count for a single session is found by adding "2" to this value
* **load_time**: TGF Load Time value in number, describes the length of the load test in MINUTES

TGF_CONFIG tablosundaki INSC_ID sütunundaki değer ile, TGF_INPUT tablosundaki data'ları bölüyoruz.
Örneğin; TGF_CONFIG tablosunda tps için value 5 ve INSC_ID değeri olarak 1 girilmişse, TGF_INPUT tablosundan maksimum 5 data çekilir. tps için value 5 ve INSC_ID değeri olarak 2 girilmişse, TGF_INPUT tablosundan 5. data'dan sonraki maksimum 5 data çekilir.

### In table TGF_INPUT
> TGF_INPUT is the table used to define subscription resources of diameter messages
* **SERVEDPARTY_IMSI** IMSI resource key of Served party
* **SERVEDPARTY_MSISDN** MSISDN resource key of Served party
* **OTHERPARTY_MSISDN** IMSI resource key of Other party
* **SERVINGHOST_ADDRESS** MSISDN resource key of Other party

### In table TGF_SESSN;
> TGF_SESSN is the table used to print the statistics of specified session
* **SESSN_ID** is TGF Test Session Id
* **INST_ID** is TGF Instance Id
* **TOTAL_REQUEST** is Total number of requests
* **TOTAL_EXPIRED** is Total number of expired request
* **TOTAL_SUCCESS** is Total number successful responses
* **TOTAL_FAIL** is Total number of fail responses
* **TOTAL_RESPONSE** is Total number of responses
* **TOTAL_SKIPPED** is Total number of unattempted requests due to missing initial response
* **TOTAL_PERIOD_CNT** is Total number of periods passed, e.g. test duration length in seconds.
* **AVRG_REQ** is Average Request Count
* **AVRG_RESP** is Average Response Count
* **AVRG_DELAY** is Average response time
* **MIN_DELAY** is Minimum response time
* **MAX_DELAY** is Maximum response time
* **START_DATE** is Test End Time
* **END_DATE** is Test session end time
* **CFG_TPS** is Transaction Per Second
* **CFG_TYPE** is Service Type: SMS, VIOCE, DATA
* **CFG_LOAD_TIME** is Test duration
* **CFG_UPDATE_CNT** is Update request count
* **CFG_THREAD_CNT** is Parallel Thread Count

### In table TGF_SESSN_DETL
> TGF_SESSN_DETL is the table used to print the detail of statistics of specified session
* **SESSN_ID** is TGF Test Session Id
* **DMTR_SESSN_ID** is Diameter Session Id
* **IMSI** is IMSI
* **REQ_TP** is 1-INITIAL, 2-UPDATE, 3-TERMINATE, 4-EVENT
* **REQ_NUM** is Diameter request number
* **EVENT_START** is Request start time
* **EVENT_DURATION** is Response time
* **RESULT_CODE** is Diameter Result Code
* **CCR_EVENT_TIMESTAMP** is CCR event time stamp value
* **METRICS** is Metric details