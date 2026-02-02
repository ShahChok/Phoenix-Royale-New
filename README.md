# c270_ca2
fark

## Docker

### Prerequisites
Make sure Docker is installed on your system. To verify:
```bash
docker --version
```

If Docker is not installed, follow these steps:

**Windows:**
1. Download Docker Desktop from https://www.docker.com/products/docker-desktop
2. Run the installer and follow the setup wizard
3. Restart your computer if prompted
4. Launch Docker Desktop and wait for it to start
5. Verify installation: `docker --version`

### Building the Docker Image
Navigate to the project directory and run:
```bash
docker build -t phoenix-royale .
```

### Running the Container
Start the container with port mapping:
```bash
docker run -d -p 3000:3000 --name phoenix-royale-app phoenix-royale
```

### Accessing the Application
Once the container is running, open your browser and navigate to:
```
http://localhost:3000
```

### Managing the Container

Check if the container is running:
```bash
docker ps
```

View container logs:
```bash
docker logs phoenix-royale-app
```

Stop the container:
```bash
docker stop phoenix-royale-app
```

Remove the container:
```bash
docker rm phoenix-royale-app
```
