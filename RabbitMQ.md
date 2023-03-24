# RabbitMQ

### exchange의 타입

- direct
: routingKey가 일치하는 큐에 메시지 전파
    
- topic
: routingKey는 점(.)으로 구분되어 있는 형식의 단어 목록으로 표현하여야 함.
  이걸 토대로 하여, 특정한 단어 그룹 단위로 큐에 메시지를 전파할 수 있음. (*, # 기호를 통하여 그룹화)
    
- headers 
: routingKey를 사용하는 대신, 메시지의 헤더를 통하여 전달 대상을 구분하여 전파

- fanout
: 모든 큐에 모든 메시지 전파. routingKey 값은 무시함.
    
    
    
### routingKey

- 여러 큐가 같은 routingKey를 가질 수 있음
    
- 각 클라이언트가 개설한 수신 큐들은 서버 측에서 보면 별개의 큐이지만, 같은 routingKey를 가지므로, 모두 메시지를 보낼 수 있음
    
