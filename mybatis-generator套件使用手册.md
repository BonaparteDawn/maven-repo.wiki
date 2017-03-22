# 1、在pom.xml文件添加指定插件
```javascript
<dependencies>
    <dependency>
        <groupId>org.mybatis</groupId>
        <artifactId>mybatis</artifactId>
        <version>3.4.1</version>
    </dependency>
</dependencies>
<pluginRepositories>
    <pluginRepository>
        <id>github.bonapartedawn</id>
        <url>https://raw.githubusercontent.com/BonaparteDawn/maven-repo/master/releases</url>
    </pluginRepository>
</pluginRepositories>
<build>
    <plugins>
        <plugin>
            <groupId>org.mybatis.generator</groupId>
            <artifactId>mybatis-generator-maven-plugin</artifactId>
            <version>1.3.2</version>
            <configuration>
                <verbose>true</verbose>
                <overwrite>true</overwrite>
                <configurationFile>src/main/resources/META-INF/db/generatorConfig.xml</configurationFile>
            </configuration>
            <dependencies>
                <dependency>
                    <groupId>mysql</groupId>
                    <artifactId>mysql-connector-java</artifactId>
                    <version>5.1.6</version>
                </dependency>
                <dependency>
                    <groupId>org.mybatis.generator</groupId>
                    <artifactId>mybatis-generator-core</artifactId>
                    <version>1.3.5</version>
                </dependency>
                <dependency>
                    <groupId>org.mybatis</groupId>
                    <artifactId>mybatis</artifactId>
                    <version>3.4.1</version>
                </dependency>
                <dependency>
                    <groupId>github.bonapartedawn</groupId>
                    <artifactId>mybatis-plugin</artifactId>
                    <version>1.0.3-RELEASE</version>
                </dependency>
            </dependencies>
        </plugin>
        <plugin>
            <groupId>github.bonapartedawn</groupId>
            <artifactId>mybatis-plugin</artifactId>
            <version>1.0.3-RELEASE</version>
            <executions>
                <execution>
                    <goals>
                        <goal>MyBatisClean</goal>
                    </goals>
                </execution>
            </executions>
            <configuration>
                <path>META-INF/db/generatorConfig.xml</path>
            </configuration>
        </plugin>
    </plugins>
</build>
```
# 2、创建generatorConfig.xml文件（在src/main/resources/META-INF/db文件夹下）
```javascript
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE generatorConfiguration PUBLIC "-//mybatis.org//DTD MyBatis Generator Configuration 1.0//EN" "http://mybatis.org/dtd/mybatis-generator-config_1_0.dtd" >
<generatorConfiguration>
	<properties resource="META-INF/db/mysql.properties"></properties>

	<context id="member" targetRuntime="MyBatis3">
		<!-- 配置内置的或者自定义的Plugin -->
		<plugin type="github.bonapartedawn.mybatis.BaseMapperGeneratorPlugin" />
		<!--自定义bean注释  -->
		<commentGenerator type="github.bonapartedawn.mybatis.MyCommentGenerator">
			<property name="javaFileEncoding" value="UTF-8" />
			<property name="suppressAllComments" value="false"/><!-- 是否取消注释 -->
			<property name="suppressDate" value="false" /> <!-- 是否生成注释代时间戳-->
		</commentGenerator>

		<!--数据库连接 -->
		<jdbcConnection driverClass="${db.driverClass}"
						connectionURL="${db.jdbcUrl}"
						userId="${db.user}"
						password="${db.password}">
		</jdbcConnection>
		<!--默认false Java type resolver will always use java.math.BigDecimal if the database column is of type DECIMAL or NUMERIC. -->
		<javaTypeResolver>
			<property name="forceBigDecimals" value="false" />
		</javaTypeResolver>
		<!--生成实体类 指定包名 以及生成的地址 （可以自定义地址，但是路径不存在不会自动创建 使用Maven生成在target目录下，会自动创建） -->
		<javaModelGenerator targetPackage="github.bonapartedawn.entity" targetProject="src/main/java">
			<property name="enableSubPackages" value="true" />
			<property name="trimStrings" value="true" />
			<!-- 是否对model添加 构造函数 -->
			<property name="constructorBased" value="false" />
		</javaModelGenerator>
		<!--生成SQLMAP文件 -->
		<sqlMapGenerator targetPackage="META-INF.db.mapper" targetProject="src/main/resources">
			<property name="enableSubPackages" value="true" />
		</sqlMapGenerator>
		<!--生成Dao文件 可以配置 type="XMLMAPPER"生成xml的dao实现 context id="DB2Tables" 修改targetRuntime="MyBatis3" -->
		<javaClientGenerator type="XMLMAPPER" targetPackage="github.bonapartedawn.mapper" targetProject="src/main/java">
			<property name="enableSubPackages" value="true" />
			<!-- 可以为所有生成的接口添加一个父接口，但是MBG只负责生成，不负责检查 -->
		</javaClientGenerator>
		<table tableName="file" domainObjectName="File">
			<property name="useActualColumnNames" value="true" />
			<generatedKey column="id" sqlStatement="MySql" identity="true" />
		</table>
	</context>
</generatorConfiguration>
```
# 3、创建mysql.properties文件（在src/main/resources/META-INF/db文件夹下）
```javascript
db.driverClass=com.mysql.jdbc.Driver
db.jdbcUrl=jdbc:mysql://127.0.0.1:3306/数据库名?&useUnicode=true&characterEncoding=utf8&zeroDateTimeBehavior=convertToNull&tinyInt1isBit=false
db.user=root
db.password=12345abc
```
# 4、配置一个maven Run/Debug Configuarations
```javascript
Name:
	mybatis-generator
Command line:
	mybatis:MyBatisClean mybatis-generator:generate
```