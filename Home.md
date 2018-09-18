Glitch Samples
=

### Core
```java
Single<GlitchClient> client = GlitchClient.builder()
		.clientId("fr681lv9fptltgo5r35nvqgczmgxap")
		.clientSecret("n3z1sxsxkim7wkh8egv3ctcwif1jx3")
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
GlitchChat chat = client.flatMapSingle(client ->GlitchChat.builder(client)
				.botCredential("<access_token>", "<refresh_token>")
				.joinChannel("ninja", "kingrichard")
				.buildAsync())
		.blockingSingle();
```

#### Listen some messages

```java
chat.listenOn(OrdinalMessageEvent.class).subscribe(event -> System.out.println(event.getMessage()))
```