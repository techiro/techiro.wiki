### curlとは
![cURL](https://user-images.githubusercontent.com/35694946/161415429-d1d676e2-bc73-4e60-a881-e13d6bb10a78.png)


```
curl -s -X GET http://localhost:3000/users | python -mjson.tool
```

## Jsonの整形
curlだと整形されていないJsonを受信するため、それを整形するために `python -mjson.tool` コマンドを利用する。
