# Tasket [![Build Status](http://travis-ci.org/kacperduras/Tasket.svg?branch=master)](http://travis-ci.org/kacperduras/Tasket) [![Codacy Badge](https://api.codacy.com/project/badge/Grade/e5a8584f4c3e42278743b26d2764de21)](https://www.codacy.com/app/kacperduras/Tasket?utm_source=github.com&amp;utm_medium=referral&amp;utm_content=kacperduras/Tasket&amp;utm_campaign=Badge_Grade)

Tasket has ready-made implementations for such environments as [Bukkit](https://bukkit.org/), [Sponge](https://www.spongepowered.org/), or [BungeeCord](https://github.com/SpigotMC/BungeeCord/). To start working with a library, you have to choose one of the ready implementations, or create your own.

#### Bukkit
```xml
<dependency>
    <groupId>pl.kacperduras</groupId>
    <artifactId>tasket-bukkit</artifactId>
    <version>@version@</version>
</dependency>
```

#### Sponge
```xml
<dependency>
    <groupId>pl.kacperduras</groupId>
    <artifactId>tasket-sponge</artifactId>
    <version>@version@</version>
</dependency>
```

#### BungeeCord
**Warning**. In this implementation, all actions are performed asynchronously, This has to do with BungeeCord API specification.

```xml
<dependency>
    <groupId>pl.kacperduras</groupId>
    <artifactId>tasket-bungee</artifactId>
    <version>@version@</version>
</dependency>
```