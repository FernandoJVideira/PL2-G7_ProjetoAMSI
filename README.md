# Stuff n' Go: Android app

Android client of Stuff n' Go, a supermarket platform. Users browse products, manage a cart and delivery addresses, place orders, take digital queue tickets for store sections and receive promotion notifications. Data comes from the REST API of the web platform.

Web platform and API: https://github.com/FernandoJVideira/PL2-G7_ProjetoPlatSI

## Course

TeSP Programação de Sistemas de Informação, Politécnico de Leiria (ESTG), 2022/23. Group PL2 G7, course unit AMSI.

## Team

- Diogo Lopes ([@drvlopes](https://github.com/drvlopes))
- Fernando Videira ([@FernandoJVideira](https://github.com/FernandoJVideira))
- Jorge Lopes ([@JorgeLopes2003](https://github.com/JorgeLopes2003))

## Features

The main screen has a bottom navigation with four tabs:

- Home: product list with search and a favorites filter. Product detail screen with quantity and add to cart / favorite.
- Queue tickets (`SenhaFragment`): list of store sections, with a detail screen to get a digital ticket (`DetalhesSeccaoActivity`).
- QR code: camera scanner (Google Mobile Vision barcode detector). If the code holds a known product id, opens that product.
- Profile: login screen when logged out. When logged in, edit profile data, manage delivery addresses (add, edit, delete) and list orders with their detail/invoice.

Top bar: cart (only when logged in) and logout. The cart screen lists lines, removes items, applies a promotion code and checks out with a chosen address and store.

Promotions arrive over MQTT (topic `promo`) and are shown as system notifications.

Products, favorites, categories, VAT, addresses and cart are also cached in a local SQLite database (`stuffngo`, `BDHelper`).

## Stack

- Java 8, Gradle, view binding.
- compileSdk 32, minSdk 26, targetSdk 32. Version 1.0, application id `pl2.g7.iamsi.stuffngo`.
- Volley 1.2.1 (HTTP/JSON), Glide 4.10.0 (images).
- Paho MQTT (`org.eclipse.paho.client.mqttv3` 1.1.0, `paho.mqtt.android` 3.3.5).
- Google Play Services Vision 11.8.0 (QR/barcode).
- AndroidX AppCompat, Navigation, ConstraintLayout, Material 1.5.0, CircularImageView, NiceSpinner.

## API connection

Hardcoded in `app/src/main/java/pl2/g7/iamsi/stuffngo/Models/Singleton.java`; there is no settings screen:

```java
private static final String IP = "10.0.2.2";
public static final String URL = "http://"+ IP +"/PL2-G7_ProjetoPlatSI";
private static final String URL_API = URL + "/backend/web/api";
```

The default `10.0.2.2` is the Android emulator alias for the host machine. The app expects the backend served by a web server at `/PL2-G7_ProjetoPlatSI` on that host. Cleartext HTTP is allowed in the manifest.

The MQTT broker address is a separate hardcoded value in `Views/MainActivity.java` (`tcp://10.0.2.2:1883`, client id `Cliente`, subscribes to `promo`).

Authentication: login sends `GET /auth` with HTTP Basic auth (username and password). The response holds a token, stored in SharedPreferences (file `SharedPreferences`, key `Token`). Later calls send the token as the `auth_key` query parameter (a few also add an `Authorization: Bearer` header).

Endpoints called (relative to `URL_API`):

| Method | Path | Use |
|---|---|---|
| GET | `/auth` | login |
| GET | `/produtos` | product list |
| GET | `/carrinho` | get cart |
| PUT | `/carrinho/produto` | add product to cart |
| PATCH | `/carrinho/produto/{id}` | remove product from cart |
| POST | `/carrinho/checkout` | place order |
| GET | `/promocao/{code}` | apply promotion code |
| GET | `/seccao/{id}` | store sections |
| GET | `/seccao/lojas` | stores |
| GET | `/seccao/senha/{id}` | digital queue ticket |
| GET, POST, DELETE | `/favorito`, `/favorito/{id}` | list, add, remove favorites |
| GET, PUT | `/user`, `/user/utilizador` | read, edit profile |
| POST, PUT, DELETE | `/morada`, `/morada/{id}` | add, edit, delete address |
| GET | `/encomenda` | list orders |
| GET | `/fatura/{id}` | order invoice |

## Setup

1. Set up and run the web platform and API from the PlatSI repo first (backend reachable under `/PL2-G7_ProjetoPlatSI/backend/web/api`). Optionally run an MQTT broker on port 1883 for promotion notifications.
2. Open this project in Android Studio and let Gradle sync.
3. Check `IP` in `Singleton.java` (and the MQTT address in `MainActivity.java`). Keep `10.0.2.2` for an emulator. For a physical device use the LAN IP of the host.
4. Build and run on an emulator or device (API 26+).

## Structure

```
app/src/main/java/pl2/g7/iamsi/stuffngo/
  Models/      data classes (Produto, Carrinho, LinhaCarrinho, Encomenda, Morada, User, Favorito, Loja, Seccao, Categoria, Iva),
               BDHelper (SQLite), Singleton (API calls, MQTT, notifications)
  Views/       MainActivity, fragments (Home, Login, Profile, EditProfile, Moradas, Qr, Senha), detail activities (Carrinho, Encomenda, DetalhesEncomenda, DetalhesMorada, DetalhesProdutos, DetalhesSeccao)
  Adapters/    list adapters (produtos, carrinho, encomendas, linhas de encomenda, moradas, seccoes)
  Listeners/   callback interfaces from Singleton to the views
  Utils/       AppJsonParser, InputFilterMinMax
app/src/main/res/  layouts, menus, drawables
```

## Status

Archived. This README was written from the code; the app was not built or run during the cleanup.
