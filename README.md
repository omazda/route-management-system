# AstroLab Route Management System

[![Java](https://img.shields.io/badge/Java-17-orange?style=flat-square&logo=java)](https://openjdk.org/projects/jdk/17/)
[![Maven](https://img.shields.io/badge/Maven-3.8+-blue?style=flat-square&logo=apache-maven)](https://maven.apache.org/)
[![gRPC](https://img.shields.io/badge/gRPC-1.50.2-green?style=flat-square&logo=grpc)](https://grpc.io/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-14-blue?style=flat-square&logo=postgresql)](https://postgresql.org/)
[![Docker](https://img.shields.io/badge/Docker-Compose-blue?style=flat-square&logo=docker)](https://docker.com/)

A distributed route management system built with Java, featuring a client-server architecture using gRPC for communication and PostgreSQL for data persistence. The system allows authenticated users to manage astronomical routes with coordinates and locations.

## 🚀 Features

- **Multi-user Authentication**: JWT-based secure authentication system
- **Route Management**: Create, update, delete, and query astronomical routes
- **Real-time Communication**: gRPC-based client-server communication
- **Data Persistence**: PostgreSQL database with structured schema
- **Containerized Deployment**: Docker Compose for easy setup
- **Multi-module Architecture**: Separated client, server, and common modules
- **Advanced Querying**: Filter routes by distance, count operations, and sorting
- **Command Pattern**: Extensible command system for route operations

## 🏗️ Architecture

The system follows a multi-tier architecture pattern:

```
┌─────────────────┐    gRPC     ┌─────────────────┐    JDBC     ┌─────────────────┐
│                 │◄───────────►│                 │◄───────────►│                 │
│     Client      │             │     Server      │             │   PostgreSQL    │
│   Application   │             │   Application   │             │    Database     │
│                 │             │                 │             │                 │
└─────────────────┘             └─────────────────┘             └─────────────────┘
```

### Modules

- **Client**: Interactive command-line interface for route management
- **Server**: gRPC service handling business logic and database operations
- **Common**: Shared Protocol Buffer definitions and data transfer objects

## 🛠️ Technology Stack

### Backend
- **Java 17**: Latest LTS version with modern language features
- **Maven**: Dependency management and build automation
- **gRPC**: High-performance RPC framework
- **Protocol Buffers**: Efficient serialization protocol
- **PostgreSQL**: Robust relational database
- **Log4j2**: Comprehensive logging framework
- **Lombok**: Reducing boilerplate code

### Security
- **JWT (JSON Web Tokens)**: Stateless authentication
- **Password Hashing**: Secure password storage with salt

### DevOps
- **Docker Compose**: Container orchestration
- **Multi-stage Docker builds**: Optimized container images

## 🚦 Getting Started

### Prerequisites

- Java 17 or higher
- Maven 3.8+
- Docker and Docker Compose
- PostgreSQL 14+ (if running without Docker)

### Quick Start with Docker

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd JavaProjectITMO-master
   ```

2. **Configure environment variables**
   ```bash
   cp .env.example .env
   # Edit .env with your configuration
   ```

3. **Start the services**
   ```bash
   docker-compose up -d
   ```

4. **Run the client**
   ```bash
   java -jar client/target/client-1.0.0-jar-with-dependencies.jar localhost 9090
   ```

### Manual Setup

1. **Build the project**
   ```bash
   mvn clean compile
   ```

2. **Set up PostgreSQL database**
   ```bash
   # Create database and run init.sql
   psql -h localhost -U postgres -d astro_db -f init.sql
   ```

3. **Start the server**
   ```bash
   java -jar server/target/server-1.0.0-jar-with-dependencies.jar 9090 localhost 5432 astro_db postgres password
   ```

4. **Start the client**
   ```bash
   java -jar client/target/client-1.0.0-jar-with-dependencies.jar localhost 9090
   ```

## 📊 Database Schema

The system uses a normalized PostgreSQL schema:

```sql
├── users (id, login, password_hash, salt)
├── Route (id, name, coordinate, creation_date, from_location_id, to_location_id, distance, owner_login)
├── Coordinates (coordinates_id, x, y)
└── Location (location_id, x, y, z, name)
```

## 🎯 Available Commands

### Authentication Commands
- `login <username> <password>` - Authenticate user
- `register <username> <password>` - Create new user account

### Route Management Commands
- `add` - Add new route
- `show` - Display all routes
- `info` - Show collection information
- `update <id>` - Update route by ID
- `remove_by_id <id>` - Remove route by ID
- `clear` - Remove all user's routes
- `add_if_max` - Add route if distance is maximum
- `add_if_min` - Add route if distance is minimum
- `remove_greater` - Remove routes with distance greater than specified
- `count_by_distance <distance>` - Count routes with exact distance
- `count_greater_than_distance <distance>` - Count routes with distance greater than specified
- `print_field_descending_distance` - Display distances in descending order
- `help` - Show available commands
- `exit` - Terminate client

## 🔧 Configuration

### Environment Variables

Create a `.env` file in the project root:

```env
POSTGRES_DB=astro_db
POSTGRES_USER=postgres
POSTGRES_PASSWORD=your_secure_password
POSTGRES_PORT=5432
GRPC_PORT=9090
```

### Server Configuration

The server accepts the following command-line arguments:
1. gRPC server port
2. Database host
3. Database port
4. Database name
5. Database username
6. Database password

### Client Configuration

The client requires:
1. Server host
2. Server port

## 🧪 Development

### Building from Source

```bash
# Build all modules
mvn clean install

# Build specific module
mvn clean install -pl client

# Generate Protocol Buffer classes
mvn protobuf:compile
mvn protobuf:compile-custom
```

### Code Formatting

The project uses Google Java Format:

```bash
mvn com.spotify.fmt:fmt-maven-plugin:format
```

### Logging

The application uses Log4j2 for comprehensive logging. Configuration is located in `src/main/resources/log4j2.xml`.

## 📈 Performance Considerations

- **Connection Pooling**: Database connections are managed efficiently
- **gRPC Streaming**: Supports streaming for large data transfers
- **JWT Tokens**: Stateless authentication reduces server memory usage
- **Protocol Buffers**: Compact binary serialization for network efficiency

## 🔒 Security Features

- **Password Security**: Passwords are hashed with individual salts
- **JWT Authentication**: Secure token-based authentication
- **Input Validation**: All user inputs are validated and sanitized
- **SQL Injection Prevention**: Prepared statements for database queries

## 📝 API Documentation

The system exposes two main gRPC services:

### AstroAuthService
- `Login(LoginRequest) → AuthResponseMessage`
- `Register(RegisterRequest) → AuthResponseMessage`

### AstroCommandService
- `ExecuteCommand(ClientRequestMessage) → ServerResponseMessage`

Detailed Protocol Buffer definitions are available in `common/src/main/resources/astro_service.proto`.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 📞 Support

For support and questions:
- Create an issue in the GitHub repository
- Contact the development team

---

**Built with ❤️ using Java and modern enterprise technologies**