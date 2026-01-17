FROM debezium/connect:2.5

# JDBC Sink Connector をダウンロードしてインストール
RUN mkdir -p /kafka/connect/kafka-connect-jdbc && \
    cd /kafka/connect/kafka-connect-jdbc && \
    curl -sO https://packages.confluent.io/maven/io/confluent/kafka-connect-jdbc/10.7.4/kafka-connect-jdbc-10.7.4.jar && \
    curl -sO https://jdbc.postgresql.org/download/postgresql-42.7.1.jar
