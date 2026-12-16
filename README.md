# Personal Portfolio Website

This is my personal portfolio website developed
as an Operating Systems project.

## Technologies Used

- HTML
- CSS
- Ubuntu Linux
- Docker
- Nginx
- Git
- GitHub Pages

## Run Using Docker

Build the image:

    sudo docker build -t my-portfolio .

Run the container:

    sudo docker run -d -p 8080:80 --name portfolio-container my-portfolio

Open http://localhost:8080 in a browser.
