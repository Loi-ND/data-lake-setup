FROM apache/hive:standalone-metastore-4.1.0

WORKDIR /opt
USER root
ENV HADOOP_CLASSPATH=${HADOOP_HOME}/share/hadoop/tools/lib/bundle-2.24.6.jar:${HADOOP_HOME}/share/hadoop/tools/lib/hadoop-aws-3.4.1.jar 
RUN curl -L https://repo1.maven.org/maven2/org/postgresql/postgresql/42.2.24/postgresql-42.2.24.jar -o ${HIVE_HOME}/lib/postgresql-42.2.24.jar
COPY ./entrypoint.sh /entrypoint.sh
RUN chown -R hive:hive ${HIVE_HOME} && \
    chown hive:hive /entrypoint.sh && chmod +x /entrypoint.sh
USER hive
EXPOSE 9083

ENTRYPOINT ["sh", "-c", "/entrypoint.sh"]