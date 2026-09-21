# Module 4: Docker with Terraform

> Within this module, we will take a working LAMP stack built with Docker Compose and make it into Terraform. Then, we will scale from one container to ten by changing a variable! Docker Compose is faster for simple local development. Terraform is better when you need reproducible infrastructure, version control, state tracking, and the ability to scale with precision. In a shared classroom environment, Terraform's `student_name` prefix and port allocation prevent the collisions that Compose cannot.

## Dockerizing the LAMP Stack

#### Project Structure

Below is a the configuration layout for my LAMP stack with explanations to what each component aims to achieve:

```
lamp-stack/
├── docker-compose.yml   # Defines services, networks, volumes
├── db/
│   └── init.sql         # Runs on MySQL first start (creates table, inserts rows)
└── php/
    ├── Dockerfile       # Builds the PHP/Apache image
    └── src/
        └── index.php    # Application code (connects to MySQL, queries DB time)
```

`docker-compose.yml` is found at the root. Docker Compose uses relative paths starting from the `docker-compose.yml` location.

#### The LAMP Stack docker-compose.yml

A LAMP stack (Linux, Apache, MySQL, PHP) is the classic web application stack. Docker Compose lets you define all three services in a single YAML file. Below shows the configuration that will be converted to Terraform in this module:

```
services:
  db:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: rootpassword
      MYSQL_DATABASE: myapp
      MYSQL_USER: appuser
      MYSQL_PASSWORD: apppassword
    volumes:
      - db_data:/var/lib/mysql
      - ./db/init.sql:/docker-entrypoint-initdb.d/init.sql
    networks:
      - lamp-network

  web:
    build:
      context: ./php
      dockerfile: Dockerfile
    ports:
      - "8080:80"
    volumes:
      - ./php/src:/var/www/html
    depends_on:
      - db
    environment:
      DB_HOST: db
      DB_USER: appuser
      DB_PASSWORD: apppassword
      DB_NAME: myapp
    networks:
      - lamp-network

volumes:
  db_data:

networks:
  lamp-network:
```

#### Running the Stack

Before creating my Terraform file, I first tried running the LAMP stack:

<img width="833" height="336" alt="image" src="https://github.com/user-attachments/assets/178d7c44-aec9-41f9-948e-0ab7a7d6a515" />


> builds and starts containers

<img width="837" height="156" alt="image" src="https://github.com/user-attachments/assets/d400f74f-3304-4348-9bf7-8d37e0c56edc" />

> checks container status (running!)

<img width="838" height="343" alt="image" src="https://github.com/user-attachments/assets/a06f145a-1ec7-4c35-b6af-f33d99623329" />

> view logs

<img width="867" height="90" alt="image" src="https://github.com/user-attachments/assets/9beb2df2-4ff6-47cf-b3ad-c0ae1ab62578" />

> tests the application

<img width="776" height="186" alt="image" src="https://github.com/user-attachments/assets/19579958-d9b6-4c25-8cd5-1c1700a0bb32" />

> tears down when done!

## From Docker Compose to Terraform 

### Creating the Terraform Project

Now that I have a working version of the LAMP stack via Docker Compose, I am going to translate it to Terraform! I created a new directory called `/terLAMP` and added the LAMP stack zip to it, omitting the `docker-compose.yml` file.

#### The Docker Terraform Provider

The `kreuzwerker/docker` provider manages Docker resources through the Docker API. It supports containers, images, networks, volumes, and registries. When I write HCL to declare my Docker infrastructure, Terraform will create it!

I am starting with my `main.tf` file and the provider block:

<img width="450" height="333" alt="image" src="https://github.com/user-attachments/assets/cc19f79b-b89f-4412-a37b-eef0b920f0f0" />

#### Adding Resources to main.tf

Now, I am going to add the resources necessary to the file below the provider block. Below is the Docker Compose equivalent, as well as my Terraform implementation:

###### Adding the Network

```
networks:
  lamp-network:
```

<img width="530" height="101" alt="image" src="https://github.com/user-attachments/assets/cc7a6f61-51d9-41e2-8607-d01f234c23a9" />

###### Adding the volume

```
volumes:
  db_data:
```

<img width="450" height="79" alt="image" src="https://github.com/user-attachments/assets/203b4c9a-384d-425c-be51-cb4117145e58" />

###### Adding the MySQL Image

```
db:
  image: mysql:8.0
```

<img width="394" height="76" alt="image" src="https://github.com/user-attachments/assets/ce0b94ba-5ec9-496a-99e5-800f284a17fd" />

###### Adding the MySQL Container

```
db:
  image: mysql:8.0
  environment:
    MYSQL_ROOT_PASSWORD: rootpassword
    MYSQL_DATABASE: myapp
    MYSQL_USER: appuser
    MYSQL_PASSWORD: apppassword
  volumes:
    - db_data:/var/lib/mysql
    - ./db/init.sql:/docker-entrypoint-initdb.d/init.sql
  networks:
    - lamp-network
```

<img width="685" height="584" alt="image" src="https://github.com/user-attachments/assets/0e371677-40e3-4615-899f-8349eca4806e" />

###### Adding the PHP Image (build)

```
web:
  build:
    context: ./php
    dockerfile: Dockerfile
```

<img width="536" height="167" alt="image" src="https://github.com/user-attachments/assets/9bb9c70d-f34f-4e67-afbe-4040624684f6" />

###### Adding the Web Container

The web container maps ports, mounts the source code, and connects to the db:

<img width="631" height="630" alt="image" src="https://github.com/user-attachments/assets/f87d916d-d6da-4b56-8ff1-52e96e43b8e5" />

## Variables and Student Isolation

Terraform reads all `.tf` files in the current directory and merges them into one configuration. Splitting variables into `variables.tf` keeps the main resource definitions clean.

Now, I am going to create a new file, `variables.tf`. This will define every variable my configuration references:

```
# variables.tf - All variable definitions for the LAMP stack

variable "student_name" {
  type        = string
  description = "Your student identifier (e.g., jsmith, mgarcia)"

  validation {
    condition     = can(regex("^[a-z]{2,10}$", var.student_name))
    error_message = "Student name must be 2-10 lowercase letters."
  }
}

variable "web_port" {
  description = "Host port for the web server"
  type        = number
  default     = 8080
}

variable "mysql_root_password" {
  description = "MySQL root password"
  type        = string
  default     = "rootpassword"
  sensitive   = true
}

variable "mysql_database" {
  description = "MySQL database name"
  type        = string
  default     = "myapp"
}

variable "mysql_user" {
  description = "MySQL application user"
  type        = string
  default     = "appuser"
}

variable "mysql_password" {
  description = "MySQL application password"
  type        = string
  default     = "apppassword"
  sensitive   = true
}

variable "web_count" {
  description = "Number of web containers to deploy"
  type        = number
  default     = 1
}
```

#### Create terraform.tfvars

Now, I create `terraform.tfvars` with my personal settings. It does not get committed to Git because it has student-specific settings/personal information. 

```
# terraform.tfvars - lthomasroy
student_name = "lthomasroy"
web_port     = 8080
```

I finally pushed my configuration to my Github, making sure to omit all files in my .gitignore!

## Scaling to 10 Containers

#### Why Scale with Terraform?

Docker Compose can scale with `docker compose up --scale web=10`, but all instances share the same name and port, which causes conflicts. Terraform gives you individual control over each container: unique names, unique ports, and independent lifecycle management.

#### Count Parameter

The `count` parameter in Terraform will create multiple instances of a resource, geting a unique index from 0 to `count - 1`. 

The below HCL are the changes made to `main.tf` to allow for scaling support:

```
resource "docker_container" "web" {
  count = var.web_count

  name  = "${var.student_name}-web-${count.index}"
  image = docker_image.web.image_id

  ports {
    internal = 80
    external = var.web_port + count.index
  }

  volumes {
    host_path      = abspath("${path.module}/php/src")
    container_path = "/var/www/html"
  }

  env = [
    "DB_HOST=${var.student_name}-db",
    "DB_USER=${var.mysql_user}",
    "DB_PASSWORD=${var.mysql_password}",
    "DB_NAME=${var.mysql_database}",
  ]

  networks_advanced {
    name = docker_network.lamp_network.name
  }

  depends_on = [docker_container.db]
}
```

#### Scaling Down to One

To set a single web container, I set my `web_count = 1` in my `terraform.tfvars`. To deploy ten, I just have to set that value to ten:

```
# terraform.tfvars - lthomasroy
student_name = "lthomasroy"
web_port     = 8080
web_count    = 1
```

#### Create outputs.tf

The last file I need to create is `outputs.tf`. This file will allow Terraform to tell me all the URLs after deployment:

<img width="524" height="329" alt="image" src="https://github.com/user-attachments/assets/d3748201-965a-4fde-bd4a-bdfbbb3d9642" />

## Deploy and Verify

Now, for the point to test it all! My final directory looks like this:

<img width="645" height="311" alt="image" src="https://github.com/user-attachments/assets/6ec4b68b-8bc6-44a4-8d86-d6c0db3e72f8" />

#### Step One: Initialize

From the project directory, I initialized via `terraform init`:

<img width="833" height="262" alt="image" src="https://github.com/user-attachments/assets/b9e3d63e-59d2-4690-8500-fe24ed8a6eac" />

#### Step Two: Plan with One Container

<img width="903" height="503" alt="image" src="https://github.com/user-attachments/assets/bce9935c-e85e-45dd-b295-9ce8375c3773" />

#### Step Three: Apply with One Container

`sudo terraform apply`

<img width="707" height="311" alt="image" src="https://github.com/user-attachments/assets/925cb5f0-8140-412d-b67e-5364b2893842" />

> Verify containers are running

<img width="1221" height="181" alt="image" src="https://github.com/user-attachments/assets/37fa173b-e974-4292-a647-d6969c81ae43" />

> Test the application

<img width="946" height="48" alt="image" src="https://github.com/user-attachments/assets/d74d9e55-3098-4e78-bdbf-36a4193a83d4" />

#### Step Four: Scale to 10

The same process is done, but with the result of having 10 web containers. This is achieved by changing the variable in `terraform.tfvars` from 1 to 10 and re-applying. It will then automatically scale!

<img width="1229" height="547" alt="image" src="https://github.com/user-attachments/assets/245adcb7-4fff-4bfd-b58c-fbcafff93c23" />

#### Step Five: Tear Down

Now that I am done, it's time to tear down! I used `terraform destroy` and removed my containers!

**this concludes my work for this lab!:)**