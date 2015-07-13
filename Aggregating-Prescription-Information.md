PillFill's primary goal is to make getting and managing your prescription history easy. This document describes the technical details of how the aggregation process works.

![Getting your medical record](https://d262ilb51hltx0.cloudfront.net/max/2000/1*7N0uLanOzHtxENrYicWYBg.png)

###Aggregating Prescription Information

Let’s try downloading our prescription data and see how we can make sense of it. We’ll start by [POSTing a RX Aggregation Request](https://developer.pillfill.com/apis/?url=/service/api-docs?group=rx-aggregation-api-v1#!/rx-aggregation-service/submitAggregateRxTask):

```JSON
{
  "username": "test@walgreens.com", 
  "password": "TestPassword123", 
  "datasource": "walgreens", 
  "dob":"1970-01-01"
}
```

When you submit this request, the account information is securely transmitted (via SSL/TLS) to the PillFill Server. A secure worker process is temporarily created to preform a one-time extraction of Rx information from the account. No credentials or sensitive information (including the username, password, or other PII) is retained after this process completes.

As of today, you can request aggregations on the [supported account types](https://developer.pillfill.com/apis/?url=/service/api-docs?group=rx-aggregation-api-v1#!/rx-aggregation-service/getSupportedAccountTypes):

* Caremark
* Catamaran
* CVS
* EnvisionRx
* ExpressScripts
* RiteAid
* Target
* Walgreens
* Walmart

Please note that **there’s really no magic here**- an existing online account is required for this to work. The username & password you submit in the aggregation request is the same used on the provider’s website.

Once you POST the request, you’ll get a status message back with a request ID that can be used to retrieve the results.

```JSON
{ 
  "taskId": "ef26ecfa-c8dd-411c-2b1f-112bfb55655a", 
  "status": "WAITING", 
  "rxListResult": [], 
  "resultCode": 0 
}
```

To check the progress of the request, [use the taskId from the perform a HTTP GET on the existing request](https://developer.pillfill.com/apis/?url=/service/api-docs?group=rx-aggregation-api-v1#!/rx-aggregation-service/getAggregateRxTask). If you submit the fictitious information from above (test@walgreens.com), you’ll get an understandable error about the account information being incorrect:

```JSON
{ 
  "taskId": "ef26ecfa-c8dd-411c-2b1f-112bfb55655a", 
  "message": "Invalid Username or Password.", 
  "status": "ERROR", 
  "rxListResult": [], 
  "resultCode": 401 
}
```

Now, let’s try it again with a real account and a valid password. While the account data is being collected, you’ll see that the service returns a `PROCESSING` interim result:

```JSON
{ 
  "taskId": "ef26ecfa-c8dd-411c-2b1f–725557787a9e", 
  "status": "PROCESSING", 
  "rxListResult": [], 
  "resultCode": 0 
}
```

The process takes about 10–30 seconds depending on how many prescriptions the account has included. You can [continue polling the same URL](https://developer.pillfill.com/apis/?url=/service/api-docs?group=rx-aggregation-api-v1#!/rx-aggregation-service/getAggregateRxTask) until the process completes:

```JSON
{ 
  "taskId": "ef26ecfa-c8dd-411c-2b1f–725557787a9e", 
  "status": "COMPLETE", 
  "rxListResult": [
    "8422450E64F0A957E066BB31D3EEF383E78339D9F7A20E232F07787CE38E4885", 
    "8BD59EDDAF8876D2FC745C64E0FD9F7A20EB985644E69B2C7F1D14531C0E43E2",
    "8CFB81608422450EAA030093D682FD75A8EE9B284FFBA17D3252BCC13DE4FD24"
  ], 
  "resultCode": 200 
}
```

Each one of the IDs in the `rxListResult` represents a single prescription. Congratulations! You now have your prescriptions extracted from your account. Now, to inspect the available data!

###Accessing a Prescription

Accessing one of the prescriptions in the RxListResult is easy. A call to the [prescription endpoint](https://developer.pillfill.com/apis/?url=/service/api-docs?group=rx-aggregation-api-v1#!/rx-aggregation-service/getPrescriptions_0) will return all of the available information about the entry:

```JSON
{ 
  "_id": "RX-8422450E64F0A957E066BB31D3EEF383E78339D9F7A20E232F07787CE38E4885", 
  "rxNumber": "901103", 
  "medicationName": "TRAMADOL HCL 50 MG TABLET", 
  "pharmacyStoreId": "CVS #5295", 
  "daysSupply": 30, 
  "quantityPerDose": 1, 
  "quantityRemaining": 120, 
  "dosesPerDay": 4, 
  "frequency": 15, 
  "isOtc": false, 
  "dispenseDate": "2014–08–14", 
  "computedInactiveAfterDate": "2014–09–14", 
  "previousDispenseDates": [ "2014–08–14" ], 
  "prescriber": "JAMES SMITH", 
  "prescriberNPI": "1011778276", 
  "quantity": "120",
  "sig": "TAKE 1 TABLET BY MOUTH EVERY 6 HOURS AS NEEDED.", 
  "ndc": "00093005805", 
  "rxNormId": "835603", 
  "ndfrtNui": "N0000160641", 
  "ndfrtName": "TRAMADOL HCL 50MG TAB", 
  "drugImageUrl": "https://www.cvs.com/webcontent/images/drug/DrugItem_7191.JPG", 
  "splId": "6D3B4049–2BFD-4874-B984–8FB231BFF27C", 
  "doseType": "Tab", 
  "source": "CVS", 
  "uuid": "8422450E64F0A957E066BB31D3EEF383E78339D9F7A20E232F07787CE38E4885" 
}
```

More information about the various fields here is available in the prescription model documentation. 