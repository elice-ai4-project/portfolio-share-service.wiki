# 프로필 사진 업로드 기능

## user api
### POST /user/upload
#### 요청
**HEADERS**
- Authorization: bearer Token 
- Content-Type: multipart/form-data 

**BODY**
- file: <업로드된 파일> `ex) image.jpg`

#### 응답 (예시)
- fieldname : 요청받은 body의 필드 이름
- originalname : 원본 사진 이름
- mimetype : 업로드 사진 확장자
- destination : 사진들이 저장될 폴더 경로
- filename : 서버에 저장된 사진 파일 이름 (오늘날짜_파일명.확장자)
- path : 서버 저장된 사진 경로
- size : 사진 용량 

```json
{
    "fieldname": "file",
    "originalname": "image.jpg",
    "mimetype": "image/jpg",
    "destination": "uploads/",
    "filename": "1648000335105_image.jpg",
    "path": "uploads\\1648000335105_image.jpg",
    "size": 63127
}
```
