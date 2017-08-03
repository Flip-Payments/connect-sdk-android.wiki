Você deve fornecer suas informações cadastradas no ambiente do Connect para inicializar a lib
```java

ConnectConfigurations config = new ConnectConfigurations();
config.setClientId("CLIENTID");
config.setClientSecret("CLIENTSECRET");
config.setHost("HOST");
config.setSchema("SCHEMA");
config.setPublicToken("PUBLICTOKEN");
config.setFingerPrintID("FINGERPRINT");

//config.setTempProfile(feedTempProfile()); // Leia na WIKI(em progresso)

Connect.initializer(config);
```

Após a configuração básica do Connect você poderá fazer o Login