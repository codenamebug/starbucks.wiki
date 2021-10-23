### 메인 페이지
`GET /api/main`

Respose Body

```json
{ 
  "mainImages" : 
     ["image링크", "image링크"]
}
```

---
### 상품조회

- COFFEE 
- CARD
- MERCHANDISE
- FOOD

`GET /api/{coffees,cards,foods,merchandises}

Response Body

```json
{
    "coffees":[{
       "coldBrew" : [
            {
            "id" : 1,
            "name" : "아메리카노",
            "image" : "https://image.istarbucks.co.kr/upload/store/skuimg/2021/04/[9200000002487]_20210426091745467.jpg"
            },
            {
            "id" : 2,
            "name" : "바닐라 라떼",
            "image" : "https://image.istarbucks.co.kr/upload/store/skuimg/2021/04/[9200000002487]_20210426091745467.jpg"             
            }
        ]
       },
       {"esspresso" : []}
    ]
}
```





