## 인증 및 유저 관련 기능 구현
1. 회원가입 <br />
[POST] /auth/register
```
request body 
{
  id: string,
  email: string,
  password: string,
  name: string,
  type: string,
}

response body
{
  access: string,
  refresh: string
}
```
2. 로그인 <br />
[POST] /auth/sign
```
request body 
{
  email: string,
  password: string
}

response body
{
  access: string,
  refresh: string
}
```
3. 리프레쉬 토큰 발급 <br /> 
[POST] /refresh
```
request header
{
  access: string,
  refresh: string
}

response body
{
  access: string,
  refresh: string
}
```

[UserEntity]
```
class UserEntity {
  id: string,
  email: string,
  password: string,
  name: string,
  type: string,
  createdAt: Date,
  updatedAt: Date,
  deletedAt: Date
}
```

<br />

## 구매 관련 기능 구현
1. 농장 전체 리스트 <br />
[GET] /farm
```
response body
{
}
```
2. 농장 품목 리스트 <br />
[GET] /farm/items
3. 주문 <br />
[POST] /farm/order
4. 결제하기 <br />
[POST] -> 네이버 페이, 카카오 페이
5. 주문서 폼 <br />
[GET] /farm/form

[FarmEntity]
```
class FarmEntity {
  id: string,
  name: string,
  category: string,
  representative: string,
  address: string,
  openTime: Date,
  closeTime: Date,
  phoneNumber: number,
  createdAt: Date,
  updatedAt: Date,
  deletedAt: Date
}
```

[ItemEntity]
```
class ItemEntity {
  id: string,
  name: string,
  category: string,
  quantity: number,
  price: number,
  img: string,
}
```

<br />