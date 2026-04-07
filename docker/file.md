# Dockerfile Instructions Cheatsheet

## Commonly Used Instructions

### `FROM` - Specifies the base image.
```dockerfile
FROM <provider>:<tag>

# Exemple
FROM python:3.12-slim
```

### `RUN` - Executes commands in a new layer.

```dockerfile
RUN <command>

# Exemple with chaining
RUN apt-get update && apt-get install -y curl
```

### `ENTRYPOINT` - Sets the main executable, cannot be override, but arguments can be appended after with docker run.

```dockerfile
# exec form (recommended)
ENTRYPOINT ["executable", "param1", "param2"]
# shell form
ENTRYPOINT exec param1 param2

# Exemple with python executable
ENTRYPOINT ["python", "app.py"]
```

### `CMD` - Default command for the container, can be override and fully replaced with docker run.

```dockerfile
# exec form (recommended)
CMD ["executable","param1","param2"]
# shell form
CMD exec param1 param2

# Exemple with python executable
CMD ["python", "app.py"]
```

- Use ENTRYPOINT for fixed command that shouldn’t change.
- Use CMD for default command that can be changed.
- Both can be used in the same file, for exemple if i want to fix the executable and change the params later on.

### `COPY` - Copy files/folders from host to image, name is chosen with dest parameters (like `cp`)

```dockerfile
COPY <src> <dest>

# Exemple
COPY app app   # Copy only a folder
COPY ./ ./     # Copy all folders/files except dockerignore
```

### `ADD` - Like COPY, but supports URLs and tar extraction.

```dockerfile
ADD <urls/tars> <dest>

# Exemple
ADD https://example.com/file.tar.gz /tmp/
```

### `WORKDIR` - Set working directory.

```dockerfile
WORKDIR <path>

# Exemple
WORKDIR /home/runner/app     # Prevent root
```

### `ENV` - Set environment variables.

```dockerfile
ENV VAR=value

# Exemple
ENV PYTHONUNBUFFERED=1
```

### `EXPOSE` - Document ports the container listens on, doesn't publish the port.

```dockerfile
EXPOSE PORT_NUMBER

# Exemple
EXPOSE 8080
```

### `VOLUME` - Declare mount points for external storage.

```dockerfile
VOLUME ["path"]

# Exemple
VOLUME ["/data"]
```

### `USER` - Switch user to prevent root running containers. See bottom file

```dockerfile
USER <username/UID>

# Exemple
USER runner
USER 10000
```

### `ARG` - Define build-time variables.

```dockerfile
ARG VAR=value

# Exemple
ARG APP_ENV=production
```

### `LABEL` - Metadata about the image.

```dockerfile
LABEL maintainer="me@example.com" version="1.0"
```

## Create a proper user, when root is not needed anymore

```dockerfile
# Create user
RUN adduser -D runner

# Create and set working directory
WORKDIR /home/runner/app

# Ensure ownership
RUN chown -R runner:runner /home/runner

# Switch user
USER runner

# Update PATH
ENV PATH="${PATH}:/home/runner/.local/bin"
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