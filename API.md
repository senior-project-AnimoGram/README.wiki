회원가입 (Signup)

URL: /signup

Method: POST

Parameters: userId, password, name, phoneNum

Description: 사용자가 회원가입할 때 제공한 정보를 MySQL 데이터베이스에 저장하고, 비밀번호는 해싱하여 저장합니다.


로그인 (Login)

URL: /login

Method: POST

Parameters: userId, password

Description: 사용자의 로그인 정보를 확인하고, 비밀번호가 일치하면 JWT 토큰을 생성하여 반환합니다.


펫 추가 (Add Pet)

URL: /addpet

Method: POST

Parameters: userId, petName, breed, age

Description: 사용자의 펫 정보를 MySQL 데이터베이스에 저장합니다.


사용자 관련 정보 가져오기 (Get User Info)

URL: /getuserinfo

Method: POST

Parameters: userId

Description: 사용자의 정보와 사용자가 등록한 펫 정보를 MySQL 데이터베이스에서 가져와 반환합니다.


글 추가 (Add Post)

URL: /addpost

Method: POST

Parameters: title, content, userId, address, image (Multipart form data)

Description: 사용자가 업로드한 이미지와 함께 글을 추가합니다. 주소와 이미지를 MySQL 데이터베이스에 저장합니다.


글 목록 가져오기 (Fetch Posts)

URL: /fetchposts

Method: GET

Description: MySQL 데이터베이스에서 모든 글을 최신순으로 가져와 반환합니다.


주소 가져오기 (Get Address)

URL: /getAddress

Method: GET

Description: MySQL 데이터베이스에서 모든 글의 주소와 감정을 가져와 반환합니다.


스티커 추가 (Put Sticker)

URL: /putsticker

Method: POST

Parameters: selectedFilterIndex, image

Description: 사용자가 업로드한 이미지에 선택한 필터를 적용하고, 결과 이미지를 반환합니다.