# Using CrossPost

- See my [blog post for more](https://mertsismanoglu.com/blog/crossposting-on-social-media-with-crosspost/)

Mastodon only

```shell
CROSSPOST_DOTENV=.env crosspost -m --file _posts/message.txt
```

Mastodon, Twitter and Bluesky

```shell
CROSSPOST_DOTENV=.env crosspost -m -t -b --file _posts/message.txt
```
