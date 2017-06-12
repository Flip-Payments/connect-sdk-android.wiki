Após a configuração básica do Connect você poderá fazer o Login


## Configurando o Manifest

Você deve adicionar a activity de Login do Connect ao seu manifest. Também é necessário adicionar uma `intent-filter` contendo seu host e seu schema cadastrado no ambiente do Connect.
```xml
 <activity android:name="com.flip.connect.presentation.login.LoginActivity">
            <intent-filter>
                <data
                    android:host="SEU_HOST"
                    android:scheme="SEU_SCHEMA" />
                <action android:name="android.intent.action.VIEW" />

                <category android:name="android.intent.category.BROWSABLE" />
                <category android:name="android.intent.category.DEFAULT" />

            </intent-filter>
        </activity>
```

## Adicionando botão de Login
Para realizar o login você deve adicionar nosso botão de Login da seguinte maneira:
```xml
  <com.flip.connect.presentation.widget.ConnectAuthenticationButton
        android:id="@+id/connectButton"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_centerHorizontal="true"
        android:layout_centerVertical="true" />
```
## Adicionar Callback para retorno do Login
```java 
 connectButton.setAccountCallback(new AccountCallback() {
            @Override
            public void success(OauthToken response) {
                Toast.makeText(MainActivity.this, "login realizado com sucesso", Toast.LENGTH_SHORT).show();
            }

            @Override
            public void error(Throwable t) {
                Toast.makeText(MainActivity.this, t.getMessage(), Toast.LENGTH_SHORT).show();
                t.printStackTrace();
            }
        });
```
