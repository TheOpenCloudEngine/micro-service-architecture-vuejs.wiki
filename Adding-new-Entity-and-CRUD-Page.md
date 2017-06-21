# Mail.java
```
package com.moornmo.ltms;

import javax.persistence.*;

/**
 * Created by uengine on 2017. 6. 21..
 */
@Entity
@Table(name="TB_MAIL")
public class Mail {

    @Id
    @GeneratedValue(strategy = GenerationType.AUTO)
    Long mailId;
        public Long getMailId() {
            return mailId;
        }
        public void setMailId(Long mailId) {
            this.mailId = mailId;
        }

    String sender;
        public String getSender() {
            return sender;
        }
        public void setSender(String sender) {
            this.sender = sender;
        }

    String recipient;
        public String getRecipient() {
            return recipient;
        }
        public void setRecipient(String recipient) {
            this.recipient = recipient;
        }
}

```


# MailRepository.java
```
package com.moornmo.ltms;

import org.springframework.data.repository.PagingAndSortingRepository;
import org.springframework.data.rest.core.annotation.RepositoryRestResource;

/**
 * Created by uengine on 2017. 6. 21..
 */
@RepositoryRestResource(collectionResourceRel = "mail", path = "mail")
public interface MailRepository extends PagingAndSortingRepository<Mail, Long>{
}

```


# mail.html
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Title</title>

    <script src="https://unpkg.com/vue"></script>
    <script src="https://unpkg.com/vue-material@0.7.1"></script>
    <link rel="stylesheet" href="https://unpkg.com/vue-material@0.7.1/dist/vue-material.css">
    <link href="https://fonts.googleapis.com/icon?family=Material+Icons" rel="stylesheet">

</head>
<body>

<script>

    Vue.use(VueMaterial)

</script>


<script src="object-grid.js"></script>
<script src="object-form.js"></script>


<div id="app">

    <object-grid ref="grid"
            java="com.moornmo.ltms.Mail"
            :online = "true"
            :data = "[]"
            :options="{pagination: true, toolbar: true}"
    >
    </object-grid>

</div>

<script>

    var app = new Vue({
        el: '#app',
        data: {
        }
    })

</script>






</body>
</html>

```