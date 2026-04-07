# Dockerfile Instructions Cheatsheet

## Commonly Used Instructions

### `FROM` - Specifies the base image.
```dockerfile
FROM :3.11-slim
```

### `RUN` - Executes commands in a new layer.

```dockerfile
RUN apt-get update && apt-get install -y curl
```

### `CMD` - Default command for the container.

```dockerfile
CMD ["python", "app.py"]
```

### `ENTRYPOINT` - Sets the main executable.

```dockerfile
ENTRYPOINT ["python"]
```

### `COPY` - Copy files/folders from host to image.

```dockerfile
COPY . /app
```

### `ADD` - Like COPY, but supports URLs and tar extraction.

```dockerfile
ADD https://example.com/file.tar.gz /tmp/
```

### `WORKDIR` - Set working directory.

```dockerfile
WORKDIR /app
```

### `ENV` - Set environment variables.

```dockerfile
ENV PYTHONUNBUFFERED=1
```

### `EXPOSE` - Document ports the container listens on.

```dockerfile
EXPOSE 8080
```

### `VOLUME` - Declare mount points for external storage.

```dockerfile
VOLUME ["/data"]
```

### `USER` - Switch user.

```dockerfile
USER appuser
```

### `ARG` - Define build-time variables.

```dockerfile
ARG APP_ENV=production
```

### `LABEL` - Metadata about the image.

```dockerfile
LABEL maintainer="me@example.com" version="1.0"
```

## Less Frequently Used Instructions

### `ONBUILD` - Triggers instructions when image is used as a base.

```dockerfile
ONBUILD COPY . /app
```

### `STOPSIGNAL` - Sets the signal to stop the container.

```dockerfile
STOPSIGNAL SIGTERM
```

### `HEALTHCHECK` - Defines a health check command.

```dockerfile
HEALTHCHECK --interval=30s CMD curl -f http://localhost/ || exit 1
```

### `SHELL` - Override default shell for `RUN`.

```dockerfile
SHELL ["powershell", "-Command"]
```