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

<img width="837" height="156" alt="image" src="https://github.com/user-attachments/assets/610e0d7f-1d31-4e6d-a9b0-28a27e1244da" />

> checks container status (running!)

<img width="838" height="343" alt="image" src="https://github.com/user-attachments/assets/93c1a048-b6d4-48c3-86f7-003f2b5b36dd" />

> view logs

<img width="867" height="90" alt="image" src="https://github.com/user-attachments/assets/b7859823-0501-4161-8cf9-36406dcae562" />

> tests the application

<img width="776" height="186" alt="image" src="https://github.com/user-attachments/assets/2add55d4-ce85-4e41-b25c-a99249579c9d" />

> tears down when done!

## From Docker Compose to Terraform 

### Creating the Terraform Project

Now that I have a working version of the LAMP stack via Docker Compose, I am going to translate it to Terraform! I created a new directory called `/terLAMP` and added the LAMP stack zip to it, omitting the `docker-compose.yml` file.

#### The Docker Terraform Provider

The `kreuzwerker/docker` provider manages Docker resources through the Docker API. It supports containers, images, networks, volumes, and registries. When I write HCL to declare my Docker infrastructure, Terraform will create it!

I am starting with my `main.tf` file and the provider block:

<img width="450" height="333" alt="image" src="https://github.com/user-attachments/assets/50059675-cbdb-472a-b7a7-de81ce53f92b" />

#### Adding Resources to main.tf

Now, I am going to add the resources necessary to the file below the provider block. Below is the Docker Compose equivalent, as well as my Terraform implementation:

###### Adding the Network

```
networks:
  lamp-network:
```

<img width="530" height="101" alt="image" src="https://github.com/user-attachments/assets/d04f8494-31db-41d5-b234-c9d1fe77458c" />

###### Adding the volume

```
volumes:
  db_data:
```

<img width="450" height="79" alt="image" src="https://github.com/user-attachments/assets/c7f20f15-b412-44c5-9502-d275286d50ca" />

###### Adding the MySQL Image

```
db:
  image: mysql:8.0
```

<img width="394" height="76" alt="image" src="https://github.com/user-attachments/assets/ae4514dd-8221-4e04-9cb5-012f27f39728" />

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

<img width="685" height="584" alt="image" src="https://github.com/user-attachments/assets/2684c13c-0ca9-4f7c-b823-0cf91164f546" />

###### Adding the PHP Image (build)

```
web:
  build:
    context: ./php
    dockerfile: Dockerfile
```

<img width="536" height="167" alt="image" src="https://github.com/user-attachments/assets/c0e4f897-9e48-4f8e-a4b6-0f0bb4b56490" />

###### Adding the Web Container

The web container maps ports, mounts the source code, and connects to the db:

<img width="631" height="630" alt="image" src="https://github.com/user-attachments/assets/15a00582-32af-454a-850c-9067c3fa2e84" />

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

<img width="524" height="329" alt="image" src="https://github.com/user-attachments/assets/c8081e15-cade-42f0-af9f-42e17fdb958e" />

## Deploy and Verify

Now, for the point to test it all! My final directory looks like this:

<img width="645" height="311" alt="image" src="https://github.com/user-attachments/assets/2afcb695-3e5e-47f7-9c1e-cff50b09d080" />

#### Step One: Initialize

From the project directory, I initialized via `terraform init`:

<img width="833" height="262" alt="image" src="https://github.com/user-attachments/assets/8f604fa6-4767-4bfd-925c-754f81f53f71" />

#### Step Two: Plan with One Container

<img width="903" height="503" alt="image" src="https://github.com/user-attachments/assets/1b6f4060-f2eb-4527-bb59-fc8ca5e371cc" />

#### Step Three: Apply with One Container

`sudo terraform apply`

<img width="707" height="311" alt="image" src="https://github.com/user-attachments/assets/51f0852c-bf12-48a5-b453-f3767ea8dfa6" />

> Verify containers are running

<img width="1221" height="181" alt="image" src="https://github.com/user-attachments/assets/43ba8766-97b1-45c7-ae8b-90373ee0479d" />

> Test the application

<img width="946" height="48" alt="image" src="https://github.com/user-attachments/assets/65af6861-31f2-4406-8f9d-fefe4111dd74" />

#### Step Four: Scale to 10

The same process is done, but with the result of having 10 web containers. This is achieved by changing the variable in `terraform.tfvars` from 1 to 10 and re-applying. It will then automatically scale!

<img width="1229" height="547" alt="image" src="https://github.com/user-attachments/assets/df181155-3254-49d8-b544-18c6acac9ffb" />

#### Step Five: Tear Down

Now that I am done, it's time to tear down! I used `terraform destroy` and removed my containers!

**this concludes my work for this lab!:)**