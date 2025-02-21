# grpc란?
- 구글에서 개발한 어느 환경에서 실행할 수 있는 최신 오픈 소스 고성능 RPC 프레임워크
- 프로토콜 버퍼를 인터페이스 정의 언어( IDL )와 기본 메시지 교환 형식으로 사용할 수 있음.
- Server/stub 구조로 이루어져 있음.
- HTTP/2 기반
- 기본적으로 gRPC는 HTTP/2 스트림 ID와 RPC 메서드명을 기반으로 요청을 구분

## Stub?
- Stub compiler 가 IDL 파일을 읽어 원하는 language 로 생성하고 파라미터를 변환(Marshalling)/역변환(Marshalling) 처리하여 RPC 프로토콜로 전달한다.(객체를 byte stream으로, byte stream을 객체로)

## Stub 종류?
Stub 유형 | 동작 방식 | 특징 | 사용 예시
-- | -- | -- | --
BlockingStub | 동기(Blocking) | 요청을 보내면 응답이 올 때까지 기다림 | 일반적인 RPC 호출, 간단한 요청-응답 처리 |
FutureStub | 비동기(Non-Blocking) | `Future`객체 반환, 응답을 기다리지 않고 다른 작업 수행 가능 | 대량 요청 처리, 비동기 작업 필요 시
AsyncStub | 콜백 기반 비동기(Non-Blocking) | 콜백(Callback) 방식으로 응답을 처리 | 스트리밍, 고성능 처리가 필요한 경우

## Protocol Buffer?
- grpc의 IDL
- 직렬화 데이터 구조
- 언어의 종속성 없이 통신하기 위한 데이터 타입을 정의해야 하는데 이를 `proto file`이라고 부름
- protofile 예제
```shell
message Person {
 string name = 1;
 int32 id = 2;
 bool has_ponycopter = 3;
}
```
이 파일을 `protoc 컴파일러`로 컴파일해서 언어에 종속적인 데이터 타입으로 변환

![images_dojun527_post_e9c54426-d17c-448e-9d9b-ba3b4e86bb98_스크린샷 2021-02-14 오후 11 09 45](https://github.com/user-attachments/assets/d794d800-184b-4f63-946f-9f662f9833c0)

# grpc 장점?

- Protocol Buffer 기반 바이너리 프로토콜을 사용해 기존 REST 등에서 사용된 JSON, XML 포맷의 text 기반 통신 비효율을 해결합니다.
- HTTP/2 특징 위에서 구현되어 통신속도가 빠릅니다.
    - Binary Framing Layer : 데이터를 바이너로 이뤄진 프레임으로 전달, 송/수신 레이어에서 다시 재조립하는 기능을 제공하는 HTTP2에서 도입된 계층
    - Multiflexing 지원. 비동기, 양방향 데이터 통신
    - 서버 푸시, 스트림 우선순위 등의 특징과 함께 성능이 대폭 개선됨

# grpc 단점?

- 데이터 스키마 수정 시 서버 및 클라이언트 코드를 모두 변경해야 합니다. - restful API와 다르게 HATEOAS를 지원하지 않음. + Client와 Server에 정의되어 있는 .proto 파일을 재정의해줘야한다.

# grpc ProtoBuffer 타입
Proto Type | Notes
-- | --
double |  
float |  
int32 | Uses variable-length encoding. Inefficient for encoding negative numbers – if your field is likely to have negative values, use sint32 instead.
int64 | Uses variable-length encoding. Inefficient for encoding negative numbers – if your field is likely to have negative values, use sint64 instead.
uint32 | Uses variable-length encoding.
uint64 | Uses variable-length encoding.
sint32 | Uses variable-length encoding. Signed int value. These more efficiently encode negative numbers than regular int32s.
sint64 | Uses variable-length encoding. Signed int value. These more efficiently encode negative numbers than regular int64s.
fixed32 | Always four bytes. More efficient than uint32 if values are often greater than 228.
fixed64 | Always eight bytes. More efficient than uint64 if values are often greater than 256.
sfixed32 | Always four bytes.
sfixed64 | Always eight bytes.
bool |  
string | A string must always contain UTF-8 encoded or 7-bit ASCII text, and cannot be longer than 232.
bytes | May contain any arbitrary sequence of bytes no longer than 232.

# gRPC의 서비스 형태
Unary RPC
클라이언트에서 요청를 보내고 서버에서 응답을 던짐

Server Streaming RPC
클라이언트에서 요청을 보내고 서버에서 스트림을 던짐

Client Streaming RPC
클라이언트에서 스트림을 서버에 던지고 서버에서 응답 받음

Bidirectional Streaming RPC
클라이언트와 서버가 서로 독립적인 스트림을 주고 받음

# 참고 문헌
[GRPC 정리](https://github.com/binghe819/TIL/blob/master/Network/grpc/grpc_java/grpc_java.md)

[GRPC Ref](https://grpc.io/docs/)

[Spring GRPC](https://docs.spring.io/spring-grpc/reference/)

[grpc vs rest](https://aws.amazon.com/ko/compare/the-difference-between-grpc-and-rest/)

[grpc 타입](https://protobuf.dev/programming-guides/proto3/)

[grpc 서비스 형태](https://breezymind.com/grpc-unary-rpc/)