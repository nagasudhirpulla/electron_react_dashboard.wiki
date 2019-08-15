Request Type  = Post
Request Path = /api/meas_data

request body
```
{"ids[]":["13206","20772"],"from_time":"14_08_2019_12_29_02","to_time":"14_08_2019_12_33_02"}
```

```
const postBody = { "ids[]": subIds, "from_time": convertDateObjToMeasDataApiTimeStr(eventPlotStartTime), "to_time": convertDateObjToMeasDataApiTimeStr(eventPlotEndTime) };
```

API Result
```
'data':{
meas_id:string: number[],
'time': string[]
}
```

fetch code available at https://bitbucket.org/nagasudhirpulla/frc_analysis/src/master/static/event_explorer.js

## make ajax post request without jquery 
https://www.dev2qa.com/ajax-xmlhttprequest-get-post-example/

https://stackoverflow.com/questions/39519246/make-xmlhttprequest-post-using-json

https://stackoverflow.com/questions/6158933/how-is-an-http-post-request-made-in-node-js