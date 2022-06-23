## 환영합니다!

2022 디미페이 채용 퍼포먼스 테스트 플러터조 서버 Repository입니다.

이 위키는 플러터조 서버 API에 접근하기 위한 방법을 설명하고 있습니다.

서버는 JWT기반 토큰을 중심으로 인증하여 작동하기에 서버 인증 플로우에 관한 서술을 추가할 예정입니다.

자세한 API명세는 오른쪽의 메뉴를 참고하여 확인해주세요.

## API 요청 방법

API 서버는, develop 브랜치를 기준으로 커밋될 때마다 서버에 자동으로 적용됩니다.
서버는 다음과 같은 도메인을 통해 접근할 수 있습니다.
```
https://dprc.tilto.kr/
```

이하의 모든 명세에서는, 절대 경로를 도메인 생략 후 서술합니다.

예로, `https://dprc.tilto.kr/v1/user/login`의 명세라면 `/v1/user/login`과 같이 표시합니다.

또한, 실사용하는 라우터에 한해서는 [JSEND 표준](https://github.com/omniti-labs/jsend)을 준수하며, 응답 타입은 대체로 다음과 같습니다.

성공시:
```typescript
{
    status: 'success',
    data: null | object | object[]
}
```

실패시 (요청 에러):
```typescript
{
    status: 'fail',
    data: {
        message: string
    }
}
```

## API 요청 테스트
이 서버에서는, 서버의 연결을 확인하기 위한 GET과 POST메소드에 매칭되는 ReturnRouter를 갖고 있습니다.
아래의 형식에 맞춰, 요청을 보내보세요!

---

### GET `/return`
```
GET https://dprc.tilto.kr/return?testquery=test
```
query : 
```
자유 (타입도 자유!) - 아무값이나 보내세요. 다 받아줍니다.
```
response :
```
알 수 없음 (타입도?) - 요청이 제대로 들어왔다면, 보낸 값을 그대로 돌려줍니다.
```

---

### POST `/return`
```
POST https://dprc.tilto.kr/return
body: {
 testquery: test
}
```
body :
```
자유 (타입도 자유!) - 아무값이나 보내세요. 다 받아줍니다.
```
response :
```
알 수 없음 (타입도?) - 요청이 제대로 들어왔다면, 보낸 값을 그대로 돌려줍니다.
```
---

## 인증

---

### POST `/auth/login`
request:
- body (googleUid나 kakaoUid 둘중 하나는 있어야 함)
  - googleUid?: string (/^[a-zA-Z0-9]+$/)
  - kakaoUid?: string (/^kakao:[0-9]+$/)

response :
```typescript
{
    status: 'success',
    data: {
        type: 'Bearer',
        refreshToken: string (JWT),
        accessToken: string (JWT, 7일 후 만기)
    }
}
```

error:
- 400
    - Lack of user information
    - Invalid user information

### POST `/auth/token`
request:
- header
    - authorization: string (Bearer + JWT)

response:
```typescript
{
    status: 'success',
    data: {
        type: 'Bearer',
        accessToken: string (JWT, 7일 후 만기)
    }
}
```

error:
- 400
	- Invalid authorization token
  - Invalid authorization header type
- 401
    - Invalid authorization token

### POST `/auth/logout`
request:
- header
    - authorization: string (Bearer + JWT)

response:
```typescript
{
    status: 'success',
    data: null
}
```

error:
- 400
	- Invalid authorization token
  - Invalid authorization header type

---

## 유저

---

### POST `/users`
request:
- body (googleUid나 kakaoUid 둘중 하나는 있어야 함)
  - link: string (/^[a-z0-9]{6,16}$/)
  - nickname: string (/^.{3,20}$/)
  - email: string
  - profileImage: string
  - description: string
  - googleUid?: string (/^[a-zA-Z0-9]+$/)
  - kakaoUid?: string (/^kakao:[0-9]+$/)

response:
```typescript
{
  status: 'success',
  data: {
    userId: string (UUID)
  }
}
```

error:
- 400
    - Invalid social information
    - Duplicated unique user information

### GET `/users`

request:
- query (?page[index]=0&page[size]=100&page[order]=desc와 같은 형태로 요청)
    - page
        - index?: string (/^[1-9][0-9]+$|^[0-9]$/, 기본 0)
        - size?: string (/^[1-9][0-9]+$|^[0-9]$/, 기본 100)
        - order?: 'desc' | 'asc' (기본 asc)

response:
```typescript
{
    status: 'success',
    data: {
      id: string (UUID),
      link: string (/^[a-z0-9]{6,16}$/),
      nickname: string (/^.{3,20}$/),
      email: string,
      profileImage: string,
      description: string
    }[]
}
```

### PATCH `/users/id/:id`
request:
- params
  - id: string (UUID)
- body
  - link?: string (/^[a-z0-9]{6,16}$/)
  - nickname?: string (/^.{3,20}$/)
  - email?: string
  - profileImage?: string
  - description?: string
- header
	- authorization: string (Bearer + JWT)

response:
```typescript
{
  status: 'success',
  (변경된 요소 + id, link, googleUid, kakaoUid 응답)
  data: {
    id: string (UUID),
    link: string (/^[a-z0-9]{6,16}$/),
    nickname?: string (/^.{3,20}$/),
    email?: string,
    profileImage?: string,
    description?: string,
    googleUid: string (/^[a-zA-Z0-9]+$/),
    kakaoUid: string (/^kakao:[0-9]+$/)
  }
}
```

error:
- 400
	- Invalid authorization token
  - Invalid authorization header type
	- Invalid user information
  - Duplicated userCondition
  - Lack of user information
- 401
	- Unauthorized user

### GET `/users/id/:id`
request:
- params
  - id: string (UUID)
- header
	- authorization?: string (Bearer + JWT)

response:

```typescript
{
  status: 'success',
  (JWT에 의한 유저 정보가 해당 유저 정보와 같다면 소셜 정보와 같이 응답)
  data: {
    id: string (UUID),
    link: string (/^[a-z0-9]{6,16}$/),
    nickname: string (/^.{3,20}$/),
    email: string,
    profileImage: string,
    description: string,
    googleUid?: string (/^[a-zA-Z0-9]+$/),
    kakaoUid?: string (/^kakao:[0-9]+$/)
  }
}
```
error:
- 400
	- Invalid authorization token
  - Invalid authorization header type

### PATCH `/users/link/:link`
request:
- params
  - link: string (/^[a-z0-9]{6,16}$/)
- body
  - link?: string (/^[a-z0-9]{6,16}$/)
  - nickname?: string (/^.{3,20}$/)
  - email?: string
  - profileImage?: string
  - description?: string
- header
	- authorization: string (Bearer + JWT)

response:
```typescript
{
  status: 'success',
  (변경된 요소 + id, link, googleUid, kakaoUid 응답)
  data: {
    id: string (UUID),
    link: string (/^[a-z0-9]{6,16}$/),
    nickname?: string (/^.{3,20}$/),
    email?: string,
    profileImage?: string,
    description?: string,
    googleUid: string (/^[a-zA-Z0-9]+$/),
    kakaoUid: string (/^kakao:[0-9]+$/)
  }
}
```

error:
- 400
	- Invalid authorization token
  - Invalid authorization header type
	- Invalid user information
  - Duplicated userCondition
  - Lack of user information
- 401
	- Unauthorized user

### GET `/users/link/:link`
request:
- params
  - link: string (/^[a-z0-9]{6,16}$/)
- header
	- authorization?: string (Bearer + JWT)

response:

```typescript
{
  status: 'success',
  (JWT에 의한 유저 정보가 해당 유저 정보와 같다면 소셜 정보와 같이 응답)
  data: {
    id: string (UUID),
    link: string (/^[a-z0-9]{6,16}$/),
    nickname: string (/^.{3,20}$/),
    email: string,
    profileImage: string,
    description: string,
    googleUid?: string (/^[a-zA-Z0-9]+$/),
    kakaoUid?: string (/^kakao:[0-9]+$/)
  }
}
```
error:
- 400
	- Invalid authorization token
  - Invalid authorization header type

### PATCH `/users/googleUid/:googleUid`
request:
- params
  - googleUid: string (/^[a-zA-Z0-9]+$/)
- body
  - link?: string (/^[a-z0-9]{6,16}$/)
  - nickname?: string (/^.{3,20}$/)
  - email?: string
  - profileImage?: string
  - description?: string
- header
	- authorization: string (Bearer + JWT)

response:
```typescript
{
  status: 'success',
  (변경된 요소 + id, link, googleUid, kakaoUid 응답)
  data: {
    id: string (UUID),
    link: string (/^[a-z0-9]{6,16}$/),
    nickname?: string (/^.{3,20}$/),
    email?: string,
    profileImage?: string,
    description?: string,
    googleUid: string (/^[a-zA-Z0-9]+$/),
    kakaoUid: string (/^kakao:[0-9]+$/)
  }
}
```

error:
- 400
	- Invalid authorization token
  - Invalid authorization header type
	- Invalid user information
  - Duplicated userCondition
  - Lack of user information
- 401
	- Unauthorized user

### GET `/users/googleUid/:googleUid`
request:
- params
  - googleUid: string (/^[a-zA-Z0-9]+$/)
- header
	- authorization?: string (Bearer + JWT)

response:

```typescript
{
  status: 'success',
  (JWT에 의한 유저 정보가 해당 유저 정보와 같다면 소셜 정보와 같이 응답)
  data: {
    id: string (UUID),
    link: string (/^[a-z0-9]{6,16}$/),
    nickname: string (/^.{3,20}$/),
    email: string,
    profileImage: string,
    description: string,
    googleUid?: string (/^[a-zA-Z0-9]+$/),
    kakaoUid?: string (/^kakao:[0-9]+$/)
  }
}
```

error:
- 400
	- Invalid authorization token
  - Invalid authorization header type

### PATCH `/users/kakaoUid/:kakaoUid`
request:
- params
  - kakaoUid: string (/^kakao:[0-9]+$/)
- body
  - link?: string (/^[a-z0-9]{6,16}$/)
  - nickname?: string (/^.{3,20}$/)
  - email?: string
  - profileImage?: string
  - description?: string
- header
	- authorization: string (Bearer + JWT)

response:
```typescript
{
  status: 'success',
  (변경된 요소 + id, link, googleUid, kakaoUid 응답)
  data: {
    id: string (UUID),
    link: string (/^[a-z0-9]{6,16}$/),
    nickname?: string (/^.{3,20}$/),
    email?: string,
    profileImage?: string,
    description?: string,
    googleUid: string (/^[a-zA-Z0-9]+$/),
    kakaoUid: string (/^kakao:[0-9]+$/)
  }
}
```

error:
- 400
	- Invalid authorization token
  - Invalid authorization header type
	- Invalid user information
  - Duplicated userCondition
  - Lack of user information
- 401
	- Unauthorized user

### GET `/users/kakaoUid/:kakaoUid`
request:
- params
  - kakaoUid: string (/^kakao:[0-9]+$/)
- header
	- authorization?: string (Bearer + JWT)

response:

```typescript
{
  status: 'success',
  (JWT에 의한 유저 정보가 해당 유저 정보와 같다면 소셜 정보와 같이 응답)
  data: {
    id: string (UUID),
    link: string (/^[a-z0-9]{6,16}$/),
    nickname: string (/^.{3,20}$/),
    email: string,
    profileImage: string,
    description: string,
    googleUid?: string (/^[a-zA-Z0-9]+$/),
    kakaoUid?: string (/^kakao:[0-9]+$/)
  }
}
```

error:
- 400
	- Invalid authorization token
  - Invalid authorization header type

---

## 글(질문)

---

### POST `/public`
request:
- body
  - title: string (/^.{1,50}$/)
  - content: string (/^.{1,4000}$/)
  - isAnnony: boolean (익명인지 여부)
- header
    - authorization: string (Bearer + JWT)

response:
```typescript
{
  status: 'success',
  data: {
    id: string (UUID)
  }
}
```

error:
- 400
	- Invalid authorization token
  - Invalid authorization header type

### GET `/public`
request:
- query (?page[index]=0&page[size]=100&page[order]=desc와 같은 형태로 요청)
    - page
        - index?: string (/^[1-9][0-9]+$|^[0-9]$/, 기본 0)
        - size?: string (/^[1-9][0-9]+$|^[0-9]$/, 기본 100)
        - order?: 'desc' | 'asc' (기본 asc)
- header
    - authorization: string (Bearer + JWT)

response:
```typescript
{
  status: 'success',
  data: {
    id: string (UUID),
    title: string (/^.{1,50}$/),
    content: string (/^.{1,4000}$/),
    createdAt: string (ISO 8601 time),
    updatedAt: string (ISO 8601 time),
    isAnnony: boolean (익명인지 여부),
    isCommunity: boolean (커뮤니티 질문인지 여부, 커뮤니티이므로 언제나 true),
    reveiverId: string | null (수신인, 커뮤니티이므로 언제나 null),
    authorId: string (UUID, 작성인),
    author: {
      id: string (UUID),
      link: string (/^[a-z0-9]{6,16}$/),
      nickname: string (/^.{3,20}$/),
      email: string,
      profileImage: string,
      description: string,
    },
    loveCount: number (좋아요 수)
  }[]
}
```

### POST `/userId/:id`
- params
    - id: (UUID, 유저)
request:
- body
  - title: string (/^.{1,50}$/)
  - content: string (/^.{1,4000}$/)
  - isAnnony: boolean (익명인지 여부)
- header
    - authorization: string (Bearer + JWT)

response:
```typescript
{
  status: 'success',
  data: {
    id: string (UUID)
  }
}
```

error:
- 400
	- Invalid authorization token
  - Invalid authorization header type


### GET `/userId/:id`
request:
- params
    - id: (UUID, 유저)
- query (?page[index]=0&page[size]=100&page[order]=desc와 같은 형태로 요청)
    - page
        - index?: string (/^[1-9][0-9]+$|^[0-9]$/, 기본 0)
        - size?: string (/^[1-9][0-9]+$|^[0-9]$/, 기본 100)
        - order?: 'desc' | 'asc' (기본 asc)
- header
    - authorization: string (Bearer + JWT)

response:
```typescript
{
  status: 'success',
  data: {
    id: string (UUID),
    title: string (/^.{1,50}$/),
    content: string (/^.{1,4000}$/),
    createdAt: string (ISO 8601 time),
    updatedAt: string (ISO 8601 time),
    isAnnony: boolean (익명인지 여부),
    isCommunity: boolean (커뮤니티 질문인지 여부, 개인이므로 언제나 false),
    reveiverId: string | null (수신인, 개인이므로 언제나 string),
    reveiver: {
      id: string (UUID),
      link: string (/^[a-z0-9]{6,16}$/),
      nickname: string (/^.{3,20}$/),
      email: string,
      profileImage: string,
      description: string,
    },
    authorId: string (UUID, 작성인),
    author: {
      id: string (UUID),
      link: string (/^[a-z0-9]{6,16}$/),
      nickname: string (/^.{3,20}$/),
      email: string,
      profileImage: string,
      description: string,
    },
    loveCount: number (좋아요 수)
  }[]
}
```

error:
- 400
	- Invalid authorization token
  - Invalid authorization header type

### PATCH `/:id`
request:
- params
    - id: (UUID, 글(질문))
- header
    - authorization: string (Bearer + JWT)
- body
    - title?: string (/^.{1,50}$/)
    - content?: string (/^.{1,4000}$/)

response:
```typescript
{
  status: 'success',
  (변경된 요소 + id 응답)
  data: {
    id: string (UUID),
    title?: string (/^.{1,50}$/),
    content?: string (/^.{1,4000}$/),
  }
}
```

error:
- 401
  - Unauthorized user
- 400
	- Invalid authorization token
  - Invalid authorization header type


### GET `/:id`
request:
- params
    - id: (UUID, 글(질문))
- header
    - authorization: string (Bearer + JWT)

response:
```typescript
{
  status: 'success',
  data: {
    id: string (UUID),
    title: string (/^.{1,50}$/),
    content: string (/^.{1,4000}$/),
    createdAt: string (ISO 8601 time),
    updatedAt: string (ISO 8601 time),
    isAnnony: boolean (익명인지 여부),
    isCommunity: boolean (커뮤니티 질문인지 여부),
    reveiverId: string | null (수신인, 커뮤니티 질문인지 여부에 따라 결정),
    (수신인, 커뮤니티 질문인지 여부에 따라 결정)
    reveiver?: {
      id: string (UUID),
      link: string (/^[a-z0-9]{6,16}$/),
      nickname: string (/^.{3,20}$/),
      email: string,
      profileImage: string,
      description: string,
    },
    authorId: string (UUID, 작성인),
    author: {
      id: string (UUID),
      link: string (/^[a-z0-9]{6,16}$/),
      nickname: string (/^.{3,20}$/),
      email: string,
      profileImage: string,
      description: string,
    },
    loveCount: number (좋아요 수)
  }[]
}
```

error:
- 400
	- Invalid authorization token
  - Invalid authorization header type

### DELETE `/:id`
request:
- params
    - id: (UUID, 글(질문))
- header
    - authorization: string (Bearer + JWT)

response:
```typescript
{
  status: 'success',
  data: null
}
```

error:
- 401
  - Unauthorized user
- 400
	- Invalid authorization token
  - Invalid authorization header type

### POST `/:id/love`
request:
- params
    - id: (UUID, 글(질문))
- header
    - authorization: string (Bearer + JWT)

response:
```typescript
{
  status: 'success',
  data: {
    id: string (UUID)
  }
}
```

error:
- 400
	- Invalid authorization token
  - Invalid authorization header type


### DELETE `/:id/love`
request:
- params
    - id: (UUID, 글(질문))
- header
    - authorization: string (Bearer + JWT)

response:
```typescript
{
  status: 'success',
  data: null
}
```

error:
- 400
	- Invalid authorization token
  - Invalid authorization header type

### POST `/:id/bookmark`
request:
- params
    - id: (UUID, 글(질문))
- header
    - authorization: string (Bearer + JWT)

response:
```typescript
{
  status: 'success',
  data: {
    id: string (UUID)
  }
}
```

error:
- 400
	- Invalid authorization token
  - Invalid authorization header type


### DELETE `/:id/bookmark`
request:
- params
    - id: (UUID, 글(질문))
- header
    - authorization: string (Bearer + JWT)

response:
```typescript
{
  status: 'success',
  data: null
}
```

error:
- 400
	- Invalid authorization token
  - Invalid authorization header type