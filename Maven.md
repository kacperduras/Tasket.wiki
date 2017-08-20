# Tasket [![Build Status](http://travis-ci.org/kacperduras/Tasket.svg?branch=master)](http://travis-ci.org/kacperduras/Tasket) [![Codacy Badge](https://api.codacy.com/project/badge/Grade/e5a8584f4c3e42278743b26d2764de21)](https://www.codacy.com/app/kacperduras/Tasket?utm_source=github.com&amp;utm_medium=referral&amp;utm_content=kacperduras/Tasket&amp;utm_campaign=Badge_Grade)

If you are interested in using my addon, you can import it into your project via [Maven](https://maven.apache.org/).

#### Repository
```xml
<repository>
    <id>kacperduras-repo</id>
    <url>https://repo.kacperduras.pl/content/groups/public/</url>
</repository>
```

You also need to add to our project [tasket-core](https://github.com/kacperduras/Tasket/tree/master/tasket-core), base for this addon before you start work:
```xml
<dependency>
    <groupId>pl.kacperduras</groupId>
    <artifactId>tasket-core</artifactId>
    <version>@version@</version>
    <scope>compile</scope>
</dependency>
```
