# Notice Board

common prefix - http://{host}:{port}/{version} 이하 API 문서에서는 생략

### GET
`/board/notice /board/notice/{notice_id}`  

request param   
```
 notice_id : long
```

### POST
`/board/notice`  

request body
```
 {
     "title" : "string",
     "content" : "string",
     "userId": "string"
 }
```

### PUT
`/board/notice`

request body
```
 {
     "id" : "long",
     "title" : "string",
     "content" : "string",
     "userId": "string"
 }
```


### DELETE 
`/board/notice/{notice_id}`

request param
```
 notice_id : long
```
