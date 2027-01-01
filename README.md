# car-site

Public host for [car.cameronbrauer.com](https://car.cameronbrauer.com), served by GitHub Pages.

This site will later host the Tesla Fleet API public key at:

```
/.well-known/appspecific/com.tesla.3p.public-key.pem
```

That key is public by design; no private keys or secrets belong in this repository.

DNS: a CNAME record at GoDaddy with name `car` pointing to `mrbrauer.github.io`.
