# Haven House — Home & Living Website

Responsive static website built with HTML, CSS and JavaScript.

## Docker
```bash
docker build -t haven-house .
docker run -d --name haven-house -p 8080:80 --restart unless-stopped haven-house
```
Open `http://localhost:8080`.

The product category filters, search, quick-add bag counter and newsletter confirmation are front-end demos. No payment or email backend is connected. Product photos and Google Fonts load from external services.
