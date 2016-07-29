# Changelog file example
Create a changelog file with _.xml_ extension.
**NOTE**: No dtd or xsd is defined yet, so just follow the example below (say file name is **mycollectionChangeset.xml**) -

    <mongoChangeLog>
      <changeSet changeId="mycollectionIndexSet">
        <script>
          db.mycollection.ensureIndex({'records.active':1});
          db.mycollection.ensureIndex({'records.active':1, 'records.domainRecord.latitude':1, 'records.domainRecord.longitude':1});
        </script>
      </changeSet>
    </mongoChangeLog>

# Spring Integration
Define a bean in your spring bean file like below -

    <?xml version="1.0" encoding="UTF-8"?>
    <beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:context="http://www.springframework.org/schema/context"
       xmlns:mongo="http://www.springframework.org/schema/data/mongo"
       xmlns:util="http://www.springframework.org/schema/util"
       xsi:schemaLocation="http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context-3.0.xsd
        http://www.springframework.org/schema/data/mongo http://www.springframework.org/schema/data/mongo/spring-mongo-1.0.xsd
        http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-3.0.xsd
        http://www.springframework.org/schema/util http://www.springframework.org/schema/util/spring-util-2.0.xsd">

      <bean id="mongoRunner" class="org.mongoinit.MongoRunner">
        <property name="mongoTemplate" ref="myMongoTemplate" />
        <property name="file" value="classpath:mongoinit/mycollectionChangeset.xml" />
      </bean>

      <bean id="mycollectionMongoTemplate" class="org.springframework.data.mongodb.core.MongoTemplate">
        <constructor-arg name="mongo" ref="mycollectionReplicaSetMongo" />
        <constructor-arg name="databaseName" value="${mongodb.databaseName}" />
        <constructor-arg name="userCredentials">
          <bean class="org.springframework.data.authentication.UserCredentials">
            <constructor-arg name="username" value="${mongodb.username}" />
            <constructor-arg name="password" value="${mongodb.password}" />
          </bean>
        </constructor-arg>
        <property name="writeConcern">
          <util:constant static-field="com.mongodb.WriteConcern.${mongodb.writeConcern}"/>
        </property>
        <property name="writeResultChecking">
          <util:constant static-field="org.springframework.data.mongodb.core.WriteResultChecking.EXCEPTION" />
        </property>
      </bean>

      <!-- Factory bean that creates the Mongo instance -->
      <mongo:mongo id="mycollectionReplicaSetMongo" replica-set="${mongodb.replicaset.nodes}" write-concern="REPLICAS_SAFE">
        <mongo:options auto-connect-retry="true" />
      </mongo:mongo>
    </beans>

# Maven dependencies
    <dependency>
      <groupId>org.springframework.data</groupId>
      <artifactId>spring-data-mongodb</artifactId>
      <version>1.0.1.RELEASE</version>
    </dependency> 