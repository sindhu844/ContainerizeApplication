
# ContainerizeApplication

# Output

<img width="899" height="472" alt="containerizeapplication_output" src="https://github.com/user-attachments/assets/5810fbb9-ff0f-4a27-a226-7cb7722ab818" />

## Project Overview

This project demonstrates how to create a simple static website using HTML and internal CSS and containerize it using Docker with Nginx as the web server.

## Steps Performed

### 1. Create a Static Website
- Created a sample static website using HTML and internal CSS.
- Created an `index.html` file containing the website content.

### 2. Create a Dockerfile
- Used the official Nginx image as the base image.
- Configured the website files to be copied into Nginx's default document root: `/usr/share/nginx/html`.
- Nginx serves static website files from this directory by default.

### 3. Build the Docker Image

Executed the following command to build the Docker image:

```bash
docker build -t imagename .
```

### 4. Run the Docker Container

Executed the following command to create and run a container:

```bash
docker run -d -p 8080:80 --name containername imagename
```

**Command explanation:**
- `-d`: Runs the container in detached mode.
- `-p 8080:80`: Maps host port 8080 to container port 80.
- `--name`: Assigns a name to the container.

### 5. Access the Website

After successfully starting the container, opened the following URL in a web browser:

`http://localhost:8080`

The static website was successfully served by Nginx from inside the Docker container.

## Technologies Used
- HTML
- CSS
- Docker
- Nginx
