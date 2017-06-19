Welcome to the micro-service-architecture-vuejs wiki!

# Prerequisite Learnings

1. Spring Data JPA :  https://spring.io/guides/gs/accessing-data-jpa/
1. Spring Data JPA with REST (Hateoas):  https://spring.io/guides/gs/accessing-data-rest/
1. Vue JS Basics  :  [here](https://github.com/TheOpenCloudEngine/micro-service-architecture-vuejs/wiki/Vue-JS-Basics)
1. Vue JS with Material design:   https://vuematerial.github.io/#/getting-started
1. Metaworks4:   http://www.metaworks4.io


# Installation

## Database services

1. Mysql database installation and set the connection information to WebConfig.java (You don't need to run any DDLs after installing database instance. JPA will automatically creates the tables from the domain class definitions and the JPA settings - PersistenceUnitProperties.CREATE_OR_EXTEND)

```
   @Bean
    public DataSource dataSource() {
        //In classpath from spring-boot-starter-web
        final Properties pool = new Properties();
        pool.put("driverClassName", "com.mysql.jdbc.Driver");
        pool.put("url", "jdbc:mysql://localhost:3306/uengine?useUnicode=true&characterEncoding=UTF8&useOldAliasMetadataBehavior=true");
        pool.put("username", "root");
        pool.put("password", "");
        pool.put("minIdle", 1);
        try {
            return new org.apache.tomcat.jdbc.pool.DataSourceFactory().createDataSource(pool);
        } catch (Exception e) {
            throw new RuntimeException(e);
        }
    }

```

1. Couchbase server (for metadata management) installation and configuration to WebConfig.java

```
    public Storage storage() {
        CouchbaseStorage storage = new CouchbaseStorage();
        storage.setBucketName("default");  //set the bucket name of couchbase installation
        storage.setServerIp("localhost");  //set the ip of couchbase installation

        return storage;
    }
```

## Back-end service
Build and run the Spring-boot application with maven:
```
mvnw spring-boot:run
```
or if you have installed the maven already, just use mvn instead:
```
mvn spring-boot:run
```

and Check the service is properly running on by visiting these url with browser:

1. Full introductory REST service:
In, Hateoas REST design style, the services are self-descriptive, so, you can get some urls of the service exposes.
```
localhost:8080
==>
{
  "_links" : {
    "product" : {
      "href" : "http://localhost:8080/product{?page,size,sort}",
      "templated" : true
    },
    "progress" : {
      "href" : "http://localhost:8080/progress{?page,size,sort}",
      "templated" : true
    },
    "profile" : {
      "href" : "http://localhost:8080/profile"
    }
  }
}
```

1. Check the Product REST(hateoas) service: Listing all of the product:
```
localhost:8080/product
==>

{
  "_embedded" : {
    "product" : [ {
      "pNo" : 1403,
      "prodNumber" : "0001",
      "deleted" : false,
      "prodName" : "wheel",
      "prodStandard" : "1",
      "prodStandard2" : "2",
      "prodStandard3" : null,
      "prodStandard4" : null,
      "curRestNum" : 1,
      "optiNum" : 1,
      "tenantId" : "tenantA",
      "props" : [ {
        "value" : "tenant-val2",
        "_links" : {
          "product" : {
            "href" : "http://localhost:8080/product/1403"
          }
        }
      }, {
        "value" : "tenant-val1",
        "_links" : {
          "product" : {
            "href" : "http://localhost:8080/product/1403"
          }
        }
      } ],
      "test" : "tenant-val1",
      "tenantProperty" : "tenant-val2",
      "_links" : {
        "self" : {
          "href" : "http://localhost:8080/product/1403"
        },
        "product" : {
          "href" : "http://localhost:8080/product/1403"
        }
      }
    }, {
      "pNo" : 1452,
      "prodNumber" : null,
      "deleted" : false,
      "prodName" : "engine",
      "prodStandard" : "xx",
      "prodStandard2" : "222",
      "prodStandard3" : "xx",
      "prodStandard4" : null,
      "curRestNum" : 1,
      "optiNum" : 1,
      "tenantId" : "tenantA",
      "props" : [ ],
      "_links" : {
        "self" : {
          "href" : "http://localhost:8080/product/1452"
        },
        "product" : {
          "href" : "http://localhost:8080/product/1452"
        }
      }
    }, {
      "pNo" : 1501,
      "prodNumber" : "0002",
      "deleted" : false,
      "prodName" : "bolt",
      "prodStandard" : "1",
      "prodStandard2" : "2",
      "prodStandard3" : "3",
      "prodStandard4" : null,
      "curRestNum" : 1,
      "optiNum" : 1,
      "tenantId" : "tenantA",
      "props" : [ {
        "value" : "avante MD",
        "_links" : {
          "product" : {
            "href" : "http://localhost:8080/product/1501"
          }
        }
      }, {
        "value" : "2",
        "_links" : {
          "product" : {
            "href" : "http://localhost:8080/product/1501"
          }
        }
      }, {
        "value" : "1",
        "_links" : {
          "product" : {
            "href" : "http://localhost:8080/product/1501"
          }
        }
      } ],
      "carType" : "avante MD",
      "test" : "1",
      "tenantProperty" : "2",
      "_links" : {
        "self" : {
          "href" : "http://localhost:8080/product/1501"
        },
        "product" : {
          "href" : "http://localhost:8080/product/1501"
        }
      }
    } ]
  },
  "_links" : {
    "self" : {
      "href" : "http://localhost:8080/product{?page,size,sort}",
      "templated" : true
    },
    "profile" : {
      "href" : "http://localhost:8080/profile/product"
    },
    "search" : {
      "href" : "http://localhost:8080/product/search"
    }
  },
  "page" : {
    "size" : 20,
    "totalElements" : 3,
    "totalPages" : 1,
    "number" : 0
  }
}
```

1. Metadata Service:  Get the class definition of requested class name in JSON
```
localhost:8080/metadata?className=com.moornmo.ltms.Product
===>
{"alwaysSubmitted":false,"designable":false,"name":"com.moornmo.ltms.Product","displayName":"제품","superClasses":["com.moornmo.ltms.Product","com.moornmo.framework.BeforeSave","com.moornmo.framework.AfterLoad"],"faceMappingByContext":null,"serviceMethodContexts":[],"faceComponentPath":"dwr/metaworks/genericfaces/ObjectFace.ejs","faceForArray":null,"faceOptions":null,"fieldDescriptors":[{"name":"prodNumber","displayName":"품번(제품코드)","className":"java.lang.String","viewFace":null,"inputFace":null,"options":null,"values":null,"defaultValue":null,"collectionClass":null,"attributes":{"display name":"ProdNumber","is key":false,"name":"ProdNumber","type":12,"extended":true}},{"name":"prodName","displayName":"품명","className":"java.lang.String","viewFace":null,"inputFace":null,"options":null,"values":null,"defaultValue":null,"collectionClass":null,"attributes":{"display name":"ProdName","namefield":true,"is key":false,"name":"ProdName","type":12,"extended":true}},{"name":"prodStandard","displayName":"대표규격","className":"java.lang.String","viewFace":null,"inputFace":null,"options":null,"values":null,"defaultValue":null,"collectionClass":null,"attributes":{"display name":"ProdStandard","is key":false,"name":"ProdStandard","type":12,"extended":true}},{"name":"prodStandard2","displayName":"규격2","className":"java.lang.String","viewFace":null,"inputFace":null,"options":null,"values":null,"defaultValue":null,"collectionClass":null,"attributes":{"display name":"ProdStandard2","is key":false,"name":"ProdStandard2","type":12,"extended":true}},{"name":"prodStandard3","displayName":"규격3","className":"java.lang.String","viewFace":null,"inputFace":null,"options":null,"values":null,"defaultValue":null,"collectionClass":null,"attributes":{"display name":"ProdStandard3","is key":false,"name":"ProdStandard3","type":12,"extended":true}},{"name":"prodStandard4","displayName":"규격4","className":"java.lang.String","viewFace":null,"inputFace":null,"options":null,"values":null,"defaultValue":null,"collectionClass":null,"attributes":{"hidden":true,"display name":"ProdStandard4","is key":false,"name":"ProdStandard4","type":12,"extended":true}},{"name":"curRestNum","displayName":"현재재고수","className":"long","viewFace":null,"inputFace":null,"options":null,"values":null,"defaultValue":null,"collectionClass":null,"attributes":{"display name":"CurRestNum","is key":false,"name":"CurRestNum","type":12,"extended":true}},{"name":"optiNum","displayName":"적정재고수","className":"long","viewFace":null,"inputFace":null,"options":null,"values":null,"defaultValue":null,"collectionClass":null,"attributes":{"display name":"OptiNum","is key":false,"name":"OptiNum","type":12,"extended":true}},{"name":"deleted","displayName":"Deleted","className":"java.lang.Boolean","viewFace":null,"inputFace":null,"options":null,"values":null,"defaultValue":null,"collectionClass":null,"attributes":{"hidden":true,"display name":"Deleted","is key":false,"name":"Deleted","type":12,"extended":true}},{"name":"props","displayName":"Props","className":"java.util.List","viewFace":null,"inputFace":null,"options":null,"values":null,"defaultValue":null,"collectionClass":"com.moornmo.ltms.Property","attributes":{"hidden":true,"display name":"Props","is key":false,"name":"Props","type":12,"extended":true}},{"name":"props_","displayName":"Props_","className":"java.util.Map","viewFace":null,"inputFace":null,"options":null,"values":null,"defaultValue":null,"collectionClass":null,"attributes":{"hidden":true,"display name":"Props_","is key":false,"name":"Props_","type":12,"extended":true}},{"name":"tenantId","displayName":"Tenant Id","className":"java.lang.String","viewFace":null,"inputFace":null,"options":null,"values":null,"defaultValue":null,"collectionClass":null,"attributes":{"hidden":true,"display name":"TenantId","is key":false,"name":"TenantId","type":12,"extended":true}},{"name":"pNo","displayName":"p No","className":"java.lang.Long","viewFace":null,"inputFace":null,"options":null,"values":null,"defaultValue":null,"collectionClass":null,"attributes":{"hidden":true,"display name":"pNo","is key":false,"name":"pNo","type":12,"extended":true}}],"autowiredFields":null,"onDropTypes":null,"keyFieldDescriptor":{"name":"pNo","displayName":"p No","className":"java.lang.Long","viewFace":null,"inputFace":null,"options":null,"values":null,"defaultValue":null,"collectionClass":null,"attributes":{"hidden":true,"display name":"pNo","is key":false,"name":"pNo","type":12,"extended":true}},"interface":false,"submittedOnDrag":false}
```

## Front-end Service

locate your current directory to the static content root:
```
cd /Users/uengine/Downloads/msavuejs/src/main/resources/static

```

# UI Components

## object-grid

### Usage
```
<div id="app">

    <object-grid ref="grid"
            :java="java"
            :filter-key="searchQuery"
            :column-changer="columnChanger"
            :online = "true"
            :data = "[]"
    >
    </object-grid>

</div>

<script>

    var app = new Vue({
        el: '#app',
        data: {
            searchQuery: '',
            java: "com.moornmo.ltms.Product",
            data:
                { curRestNum: 1,  optiNum: 1, props:[]},
            columnChanger: function(columns){
                columns.push({
                    displayName: '코드',
                    name: 'code',
                    computed: function(item){
                        return item.prodNumber + "-" + item.prodName + "-" + item.prodStandard;
                    }
                })
            }
        }
    })


</script>

```

### Options
 - java: Java class name that is the domain class. The field definitions of the java class will be the grid's column
 - column-changer:  A callback function to be invoked when the column list has been extracted from the metadata server. In application, you may add, delete or change columns for the application-specific requirements.
 - options:  option key-value when to render this component: keys are: 'toolbar', 'pagination', 'sorting', 'editable' 

### How it implemented

- 

