* 회원가입 (Signup)

URL: /signup

Method: POST

Parameters: userId, password, name, phoneNum

Description: 사용자가 회원가입할 때 제공한 정보를 MySQL 데이터베이스에 저장하고, 비밀번호는 해싱하여 저장합니다.


* 로그인 (Login)

URL: /login

Method: POST

Parameters: userId, password

Description: 사용자의 로그인 정보를 확인하고, 비밀번호가 일치하면 JWT 토큰을 생성하여 반환합니다.


* 펫 추가 (Add Pet)

URL: /addpet

Method: POST

Parameters: userId, petName, breed, age

Description: 사용자의 펫 정보를 MySQL 데이터베이스에 저장합니다.


* 사용자 관련 정보 가져오기 (Get User Info)

URL: /getuserinfo

Method: POST

Parameters: userId

Description: 사용자의 정보와 사용자가 등록한 펫 정보를 MySQL 데이터베이스에서 가져와 반환합니다.


* Predict Image (이미지 예측)

URL: /predictimage

Method: POST

Parameters: image (Multipart form data)

Description: 사용자가 업로드한 이미지를 기반으로 품종 및 감정을 예측합니다. Python 스크립트를 실행하여 결과를 얻고, 해당 결과를 JSON 형식으로 반환합니다. 이미지는 처리가 완료된 후 삭제됩니다.

* 스티커 추가 (Put Sticker)

URL: /putsticker

Method: POST

Parameters: selectedFilterIndex, image

Description: 사용자가 업로드한 이미지에 선택한 필터를 적용하고, 결과 이미지를 반환합니다.


* 모든 댓글 조회 (Get All Comments)

URL: /post/comment/all-comments

Method: GET

Parameters:

Description: 모든 댓글을 조회합니다. JWT 토큰을 확인합니다.

* 특정 게시글의 모든 댓글 조회 (Get Comments by Post ID)

URL: /post/comment/post/{postId}/comments

Method: GET

Parameters: postId (Path Variable)

Description: 특정 게시글에 대한 모든 댓글을 조회합니다. JWT 토큰을 확인합니다.

* 특정 사용자가 작성한 모든 댓글 조회 (Get Comments by User ID)

URL: /post/comment/user/{userId}/comments

Method: GET

Parameters: userId (Path Variable)

Description: 특정 사용자가 작성한 모든 댓글을 조회합니다. JWT 토큰을 확인합니다.

* 댓글 작성 (Create Comment)

URL: /post/comment/create/{postId}

Method: POST

Parameters: postId (Path Variable)

Description: 특정 게시글에 대한 댓글을 작성합니다. JWT 토큰을 확인하고, 작성한 댓글을 저장합니다.

* 댓글 수정 (Update Comment)

URL: /post/comment/update/{commentId}

Method: POST

Parameters: commentId (Path Variable)

Description: 특정 댓글을 수정합니다. JWT 토큰을 확인하고, 댓글을 업데이트합니다.

* 댓글 삭제 (Delete Comment)

URL: /post/comment/{commentId}/delete

Method: DELETE

Parameters: commentId (Path Variable)

Description: 특정 댓글을 삭제합니다. JWT 토큰을 확인하고, 댓글을 삭제합니다.

* 모든 게시글 불러오기 (Get All Posts)

URL: /post/all-posts

Method: GET

Parameters:

Description: 모든 게시글을 불러옵니다. JWT 토큰을 확인합니다.

* 게시글 ID로 게시글 조회 (Get Post by Post ID)

URL: /post/{postId}

Method: GET

Parameters: postId (Path Variable)

Description: 특정 게시글 ID로 게시글을 조회합니다. JWT 토큰을 확인합니다.

* 회원이 작성한 모든 게시글 불러오기 (Get All Posts by User ID)

URL: /post/user/{requestedUserId}

Method: GET

Parameters: requestedUserId (Path Variable)

Description: 특정 사용자가 작성한 모든 게시글을 불러옵니다. JWT 토큰을 확인합니다.

* 해쉬태그로 게시글 조회수 순서로 불러오기 (Get Posts by Hashtag Sorted by Views)

URL: /post/hashtag/{hashtag}

Method: GET

Parameters: hashtag (Path Variable)

Description: 해쉬태그로 조회수 많은 순서로 게시글을 불러옵니다. JWT 토큰을 확인합니다.

* 제목으로 게시글 조회수 순서로 불러오기 (Get Posts by Title Containing Sorted by Views)

URL: /post/title/{title}

Method: GET

Parameters: title (Path Variable)

Description: 제목으로 조회수 많은 순서로 게시글을 불러옵니다. JWT 토큰을 확인합니다.

* 회원이 좋아요한 게시글 불러오기 (Get All Posts Liked by User)

URL: /post/like-posts

Method: GET

Parameters:

Description: 회원이 좋아요한 게시글을 불러옵니다. JWT 토큰을 확인합니다.

* 게시글 좋아요 증가 (Increase Post Likes)

URL: /post/likes/increase/{postId}

Method: GET

Parameters: postId (Path Variable)

Description: 게시글 좋아요 수를 하나 증가시킵니다. JWT 토큰을 확인합니다.

* 게시글 좋아요 감소 (Decrease Post Likes)

URL: /post/likes/decrease/{postId}

Method: DELETE

Parameters: postId (Path Variable)

Description: 게시글 좋아요 수를 하나 감소시킵니다. JWT 토큰을 확인합니다.

* 게시글 작성 (Create Post)

URL: /post/create-post

Method: POST

Parameters: PostRequestDto (Request Body)
Description: 새로운 게시글을 작성합니다. JWT 토큰을 확인하고, 필요한 정보(제목, 내용, 해쉬태그, 공개여부, 썸네일 이미지 주소, 회원 ID, 댓글 허용여부, 시리즈 ID)를 받아 저장합니다.

* 게시글 수정 (Update Post)

URL: /post/update-post/{postId}

Method: PUT

Parameters: postId (Path Variable), PostUpdateDto (Request Body)

Description: 기존 게시글을 수정합니다. JWT 토큰을 확인하고, 필요한 정보(제목, 내용, 해쉬태그, 공개여부, 썸네일, 시리즈 ID)를 받아 업데이트합니다.

* 게시글 삭제 (Delete Post)

URL: /post/delete-post/{postId}

Method: DELETE

Parameters: postId (Path Variable)

Description: 특정 게시글을 삭제합니다. JWT 토큰을 확인합니다.

* S3 파일 업로드 (S3 File Upload)

URL: /post/s3/upload/{postId}

Method: POST

Parameters: image (Multipart File), postId (Path Variable)

Description: S3에 파일을 업로드하고, S3 저장 경로를 반환합니다. JWT 토큰을 확인합니다.

* S3 파일 삭제 (S3 File Delete)

URL: /post/s3/delete/{postId}

Method: DELETE

Parameters: path (Request Param), postId (Path Variable)

Description: S3에 저장된 파일을 삭제합니다. JWT 토큰을 확인합니다.

* 게시글의 모든 이미지 주소 불러오기 (Get All Images from Post)

URL: /post/images/{postId}

Method: GET

Parameters: postId (Path Variable)

Description: 해당 게시글에 대한 모든 이미지 주소를 불러옵니다. JWT 토큰을 확인합니다.
