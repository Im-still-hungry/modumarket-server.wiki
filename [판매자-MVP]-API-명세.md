- [ ]  상품 등록 CRUD

### 컬렉션

1. Base Entity

```jsx
{
	createdAt: Date, => ToString 변환
	updatedAt: Date, => ToString 변환
	deletedAt: Date, => ToString 변환
}
```

1. 판매자 정보 컬렉션

```jsx
유저 ( 판매자 === 농사꾼 )
interface seller {
	_id: mongoose id,   
	name: string,           not null    max: 20
	phoneNumber: string,    not null    max: 30
	address: string,        not null    max: 100
	email: string,          not null    max: 50   unique
	status: enum.seller     null     seller, buyer, guest => Default guest
}
```

1. 상품 컬렉션

```jsx
상품
interface item {
	_id: mongoose id,
	productName: string,            not null    max: 50,
	sellerName: string,             not null    max: 100
	address: string,                not null    max: 100
	description: string,            not null    max: 1000,
	phoneNumber: string             not null    max: 50,
	imgUrl: array<string>,          not null    0번째 인덱스가 대표 이미지
	category: enum,                 not null    example: 수산물, 농산물, 과일, blah blah
	price: number,                  not null
	userId: user 컬렉션 _id,        
	thePlaceOfOrigin: string,       not null    max: 50
	
	// 수량
	quantity: number,
	// 단위
	unit: number,
	// 포장 방법
	packaging: enum 
	// 몇 평
	acreage: number 

	review: array<string> => array 마다 max 유효성 검사
}
```

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/49a8156a-405b-4fad-b64b-46f38953cea1/Untitled.png)

1. 후기 

```jsx
후기 
{
	_id: mongoose Id
	title: string,             not null
	description: string,       not null    max : 150
	starScore: number          not null    max : 5
	reviewImg: array<string>   null
	userId: mongoose.userId
}
```

- Work Flow
1. 로그인 ⇒ 상품 등록
2. 로그인 ⇒ 상품 상세보기
3. 로그인 ⇒ 상품 상세 보기 ⇒ 상품 수정
4. 로그인 ⇒ 상품 상세 보기 ⇒ 상품 삭제
5. 로그인 ⇒ 상품 상세 보기 ⇒ 리뷰 등록
6. 로그인 ⇒ 상품 상세 보기 ⇒ 리뷰 삭제
7. 로그인 ⇒ 상품 상세 보기 ⇒ 리뷰 수정

- Response Format

```jsx
{
	result: {} <= 결과 들어 있음.
	statusCode: number,
	message: string
}
```

## 상품 등록 CRUD

### CREATE

1.  상품 등록
- POST /product
    - Body
        - Required: name, address, description, imgFile, category, price, thePlaceOfOrigin, **packaging, unit, quantity,** acreage
    
- Response DTO

```jsx
statusCode: 201

{
	productName: "감",
	sellerName: "홍천군 마을회관",
	address: "강원도 홍천군 ...",
	description: "맛있읍니다.",
	phoneNumber: "010-1111-1111",
	imgUrl: [
		"http://www.guidecrops.com/index.htm",
		"https://www.google.com/",
	],
	category: "과일",
	price: "20000",
	thePlaceOfOrigin: "홍천군",
}
```

### READ

1. 상품 전체 가져오기
- GET /product?page=1&perPage=5&sort=최신순

- Response DTO

```jsx
statusCode: 200

[
	{
		productName: "감",
		sellerName: "홍천군 마을회관"
		address: "강원도 홍천군 ...",
		imgUrl: "http://www.guidecrops.com/index.htm",
		price: "20000",
	},
	{
		productName: "포도",
		sellerName: "고성군 마을회관"
		address: "강원도 고성군 ...",
		imgUrl: "http://www.guidecrops.com/index.htm",
		price: "30000",
	},
	{
		productName: "고등어",
		sellerName: "속초시 마을회관"
		address: "강원도 속초시 ...",
		imgUrl: "http://www.guidecrops.com/index.htm",
		price: "40000",
	}
]
```

1. 상품 카테고리 별 가져오기
- GET /product?page=1&perPage=5&category=과일
- category body or query ⇒ 선택 사항

- Response DTO

```jsx
statusCode: 200

[
	{
		productName: "감",
		sellerName: "홍천군 마을회관"
		address: "강원도 홍천군 ...",
		imgUrl: "http://www.guidecrops.com/index.htm",
		price: "20000",
	},
	{
		productName: "포도",
		sellerName: "고성군 마을회관"
		address: "강원도 고성군 ...",
		imgUrl: "http://www.guidecrops.com/index.htm",
		price: "30000",
	}
]
```

1. 상품 상세 가져오기
- GET /product/{productId}

- Response DTO

```jsx
statusCode: 200

{
		productName: "감",
		sellerName: "홍천군 마을회관"
		address: "강원도 홍천군 ...",
		description: "맛있읍니다",
		phoneNumber: "010-1111-1111",
		imgUrl: [
				"http://www.guidecrops.com/index.htm",
				"http://helloworld.com"
		],
		price: "20000",
		category: "과일",
		price: 20000,
		thePlacOfOrigin: "홍천군"
	},
	review: [
		~~~
	]
}
```

1. 유저가 등록한 상품 가져오기
- GET /product
    - Header: 토큰

- Response DTO

```jsx
statusCode: 200

[
	{
		productName: "감",
		sellerName: "홍천군 마을회관"
		address: "강원도 홍천군 ...",
		imgUrl: "http://www.guidecrops.com/index.htm",
		price: "20000",
	},
	{
		productName: "포도",
		sellerName: "고성군 마을회관"
		address: "강원도 고성군 ...",
		imgUrl: "http://www.guidecrops.com/index.htm",
		price: "30000",
	}
]
```

### UPDATE

1. 상품 상세 수정하기 ⇒ UI에 따라 PATCH (  개별로 수정 할 것인지, 한 번에 수정 할 것인지 확정 후 작성 )
- PUT /product/{productId}

### DELETE

1. 상품 삭제하기
- DELETE /product/{productId}
    - Header: 토큰

- Response DTO

```jsx
statusCode: 200

`{productId}: 삭제되었습니다.`
```

### 후기 등록 CRUD

### CREATE

1. 유저 후기 등록하기
- POST /product/{productId}/review
    - Header: 토큰
    - Body

```jsx
{
	title: "감사히 잘 받았습니다."
	description: "너무 맜있었어요!!",
	starScore: 5
}
```

- Response DTO

```jsx
statusCode: 201

{
	title: "감사히 잘 받았습니다.",
	description: "너무 맛있었어요!!",
	starScore: 5
}
```

### UPDATE

1. 유저 후기 수정하기
- PUT /product/{productId}/review
    - Header: 토큰
    - Body

```jsx
{
	title: "감 구매 후기"
	description: "너무 좋아요!",
	starScore: 4
}
```

### DELETE

1. 유저 후기 삭제하기
- DELETE /product/{productId}/review
    - Header: 토큰