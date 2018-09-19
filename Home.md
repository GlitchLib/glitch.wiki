Glitch Samples
=

### Core
```java
Single<GlitchClient> client = GlitchClient.builder()
		.clientId("<client_id>")
		.clientSecret("<client_secret>")
		.defaultScopes(Scope.CHAT_LOGIN)
		.buildAsync();
```

#### Manage Credential 

Sample is on JDK8: 

```java
Single<Credential> credential = client.map(c -> c.getCredentialManager()
		.buildFromCredentials("<access_token>", "<refresh_token>"))
```

### Chat

```java
GlitchChat chat = client.flatMap(client -> GlitchChat.builder(client)
				.botCredential("<access_token>", "<refresh_token>")
				.joinChannel("ninja", "kingrichard")
				.buildAsync())
		.blockingGet();
```

#### Listen some messages

```java
chat.listenOn(OrdinalMessageEvent.class).subscribe(event -> System.out.println(event.getMessage()))
```

#### Initialize connection

```java
chat.connect();
```