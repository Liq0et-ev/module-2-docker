cat > README.md << 'EOF'
# Portfolio Website — Docker Compose Challenge

A simple static portfolio website served with Nginx, using Docker Compose.

## Project Structure

challenge/
├── docker-compose.yml
├── website/
│   ├── index.html
│   └── style.css
└── README.md

## Requirements

- Docker
- Docker Compose

## Important Note

On this machine, Docker commands require `sudo` because the user account
is not yet part of the `docker` group. All commands below use `sudo`.

## Setup & Usage

### Start the website
sudo docker-compose up -d

### Check container status
sudo docker-compose ps

### View the website
Open a browser and go to: http://localhost

Or with curl:
sudo curl http://localhost:80

### View logs
sudo docker-compose logs

### Stop the website
sudo docker-compose down

## Troubleshooting

### permission denied ... /var/run/docker.sock
This means the current user isn't in the docker group yet, so all
Docker commands must be run with sudo. To fix permanently:

sudo usermod -aG docker $USER

Then log out and log back in. After that, docker-compose commands
work without sudo.

### Port 80 already in use
Change the port mapping in docker-compose.yml:

ports:
  - "8080:80"

Then visit http://localhost:8080 instead.

## Notes

- Website files live in website/ and are mounted as a volume into
  the Nginx container, so edits don't require rebuilding the image.
- The container uses restart: unless-stopped, so it restarts
  automatically if it stops unexpectedly.
EOF
