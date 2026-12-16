The [learn-c3.org](https://learn-c3.org) website source code.

## Contributing
If you have any suggestions for what could be added or changed, feel free
to open an issue or PR.

This website is built with Hugo. Code runs in the browser with
[c3-embed.zip](https://github.com/c3lang/c3-playground/releases/latest/download/c3-embed.zip).
Fetch it once:

```
curl -fsSL -o c3-embed.zip https://github.com/c3lang/c3-playground/releases/latest/download/c3-embed.zip
unzip c3-embed.zip -d static/c3 -x example.html README.md
```

Then run it locally with `hugo server` or with docker using:

```
docker run --rm -it -v "$(pwd)":/project -p 1313:1313 ghcr.io/gohugoio/hugo:latest server --bind 0.0.0.0
```

