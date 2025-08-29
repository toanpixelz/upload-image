# Image Upload Service

A flexible and scalable image upload service built with NestJS, supporting both AWS S3 and Cloudflare R2 storage providers with advanced image processing capabilities.

## Features

- 🚀 **Multiple Storage Providers**: AWS S3 and Cloudflare R2 support
- 📤 **Flexible Upload Methods**: Direct upload, URL upload, batch upload, and resumable upload
- 🖼️ **Image Processing**: Automatic resizing, optimization, thumbnail generation, and watermarking
- 🔐 **Security**: JWT authentication, file validation, rate limiting, and malware scanning
- 📊 **Monitoring**: Health checks, metrics, and comprehensive logging
- 🐳 **Docker Ready**: Complete containerization with Docker and Docker Compose
- 🔄 **Retry Logic**: Built-in retry mechanism for failed operations
- 📝 **TypeScript**: Fully typed codebase for better development experience

## Tech Stack

- **Framework**: NestJS (Node.js)
- **Database**: MongoDB with Mongoose ODM
- **Storage**: AWS S3 / Cloudflare R2
- **Image Processing**: Sharp
- **Authentication**: JWT with Passport
- **Validation**: class-validator & class-transformer
- **Containerization**: Docker & Docker Compose
- **Load Balancer**: Nginx (optional)

## Quick Start

### Using Docker Compose (Recommended)

1. Clone the repository:
```bash
git clone <repository-url>
cd image-upload-service
```

2. Copy environment variables:
```bash
cp env.example .env
```

3. Configure your environment variables in `.env`:
```env
# AWS S3 Configuration
AWS_ACCESS_KEY_ID=your_aws_access_key
AWS_SECRET_ACCESS_KEY=your_aws_secret_key
AWS_REGION=us-east-1
AWS_S3_BUCKET=your-s3-bucket

# Cloudflare R2 Configuration
CLOUDFLARE_ACCOUNT_ID=your_cloudflare_account_id
CLOUDFLARE_ACCESS_KEY_ID=your_r2_access_key
CLOUDFLARE_SECRET_ACCESS_KEY=your_r2_secret_key
CLOUDFLARE_BUCKET_NAME=your-r2-bucket

# Other configurations...
```

4. Start the services:
```bash
docker-compose up -d
```

5. The service will be available at:
- API: http://localhost:3000
- Health Check: http://localhost:3000/api/v1/health
- MongoDB: localhost:27017
- Redis: localhost:6379

### Manual Installation

1. Install dependencies:
```bash
npm install
```

2. Start MongoDB and Redis locally

3. Configure environment variables

4. Start the application:
```bash
# Development
npm run start:dev

# Production
npm run build
npm run start:prod
```

## API Endpoints

### Upload Endpoints

#### Direct File Upload
```http
POST /api/v1/upload/file
Content-Type: multipart/form-data

Body:
- file: <image file>
- storageProvider: aws | cloudflare (optional)
- enableProcessing: boolean (optional)
- generateThumbnails: boolean (optional)
- tags: string[] (optional)
```

#### URL Upload
```http
POST /api/v1/upload/url
Content-Type: application/json

{
  "url": "https://example.com/image.jpg",
  "storageProvider": "aws",
  "enableProcessing": true,
  "generateThumbnails": true,
  "tags": ["tag1", "tag2"]
}
```

#### Batch Upload
```http
POST /api/v1/upload/batch
Content-Type: multipart/form-data

Body:
- files: <multiple image files>
- storageProvider: aws | cloudflare (optional)
- enableProcessing: boolean (optional)
```

#### Resumable Upload
```http
# 1. Initiate resumable upload
POST /api/v1/upload/resumable/initiate
{
  "originalName": "large-image.jpg",
  "size": 52428800,
  "mimeType": "image/jpeg"
}

# 2. Upload chunks
POST /api/v1/upload/resumable/{sessionId}/chunk
Content-Type: multipart/form-data
- chunk: <file chunk>
- chunkIndex: number

# 3. Complete upload
POST /api/v1/upload/resumable/{sessionId}/complete
```

### Management Endpoints

```http
# Get images with pagination and filtering
GET /api/v1/images?limit=10&page=1&search=query&tags=tag1,tag2

# Get specific image
GET /api/v1/images/{id}

# Update image metadata
PATCH /api/v1/images/{id}
{
  "tags": ["new-tag1", "new-tag2"]
}

# Delete image (soft delete)
DELETE /api/v1/images/{id}

# Get image metadata
GET /api/v1/images/{id}/metadata

# Reprocess image
POST /api/v1/images/{id}/reprocess
```

### Utility Endpoints

```http
# Generate presigned URL
GET /api/v1/upload/presigned-url?key=image.jpg&provider=aws&expiresIn=3600

# Health check
GET /api/v1/health

# Storage statistics
GET /api/v1/storage/stats
```

## Configuration

### Environment Variables

See `env.example` for all available configuration options:

- **Database**: MongoDB connection settings
- **Storage**: AWS S3 and Cloudflare R2 credentials
- **Image Processing**: Quality, thumbnail sizes, optimization settings
- **Security**: JWT secret, rate limiting, CORS settings
- **Monitoring**: Logging level, metrics configuration

### Feature Flags

The service supports feature flags to enable/disable functionality:

```typescript
{
  enableImageProcessing: true,
  enableThumbnailGeneration: true,
  enableWatermark: false,
  enableResumableUpload: true,
  enableBatchUpload: true,
  enableMetadataExtraction: true,
  enableCrossProviderBackup: false
}
```

## Image Processing

### Supported Formats

- **Input**: JPEG, PNG, WebP, GIF, SVG, BMP, TIFF, ICO, AVIF, HEIC, HEIF
- **Output**: JPEG, PNG, WebP, AVIF, TIFF

### Processing Features

- **Resizing**: Automatic resizing with multiple fit options
- **Optimization**: Quality-based compression
- **Thumbnails**: Configurable thumbnail sizes (default: 150px, 300px, 600px)
- **Format Conversion**: Convert between supported formats
- **Watermarking**: Text and image watermarks
- **Metadata Extraction**: EXIF data extraction

## Security Features

### File Validation

- MIME type validation
- File signature verification
- File size limits
- Malware scanning (configurable)

### Access Control

- JWT-based authentication
- Rate limiting (configurable per endpoint)
- CORS protection
- Security headers via Helmet

### Data Protection

- Input sanitization
- Secure file storage
- Signed URLs with expiration
- Soft delete with TTL

## Monitoring & Health Checks

### Health Check Response
```json
{
  "status": "ok",
  "database": true,
  "storage": true,
  "imageProcessor": true,
  "timestamp": "2024-01-01T00:00:00.000Z"
}
```

### Storage Statistics
```json
{
  "byProvider": [
    {
      "provider": "aws",
      "count": 150,
      "totalSizeMB": 1024.5,
      "avgSize": 6.83
    }
  ],
  "overall": {
    "totalFiles": 200,
    "totalSizeGB": 2.1,
    "avgSize": 10.5
  }
}
```

## Error Handling

The service implements comprehensive error handling with specific error types:

- `INVALID_FILE_TYPE`: Unsupported file format
- `FILE_TOO_LARGE`: File exceeds size limit
- `STORAGE_ERROR`: Storage provider issues
- `PROCESSING_ERROR`: Image processing failures
- `NETWORK_ERROR`: Network-related issues
- `QUOTA_EXCEEDED`: Storage quota exceeded
- `AUTHENTICATION_ERROR`: Authentication failures

## Deployment

### Production Considerations

1. **Environment Variables**: Secure all sensitive credentials
2. **SSL/TLS**: Enable HTTPS with proper certificates
3. **Database**: Use MongoDB Atlas or managed MongoDB
4. **Storage**: Configure proper IAM roles and bucket policies
5. **Monitoring**: Set up logging and monitoring solutions
6. **Scaling**: Configure horizontal scaling and load balancing

### Docker Production

```bash
# Build production image
docker build -t image-upload-service:latest .

# Run with production environment
docker run -d \
  --name image-upload-service \
  -p 3000:3000 \
  --env-file .env.production \
  image-upload-service:latest
```

## Development

### Prerequisites

- Node.js 18+
- MongoDB 7.0+
- Redis 7.2+
- AWS S3 or Cloudflare R2 account

### Setup

```bash
# Install dependencies
npm install

# Start development server
npm run start:dev

# Run tests
npm run test

# Run e2e tests
npm run test:e2e

# Build for production
npm run build
```

### Project Structure

```
src/
├── common/           # Shared utilities and services
├── config/           # Configuration management
├── database/         # Database schemas and modules
├── decorators/       # Custom decorators
├── filters/          # Exception filters
├── guards/           # Authentication guards
├── interceptors/     # Request/response interceptors
├── interfaces/       # TypeScript interfaces
├── modules/          # Feature modules
│   ├── auth/         # Authentication module
│   ├── image-processing/  # Image processing service
│   ├── storage/      # Storage providers
│   └── upload/       # Upload service and controllers
├── pipes/            # Validation pipes
└── types/            # TypeScript type definitions
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests for new functionality
5. Ensure all tests pass
6. Submit a pull request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Support

For support and questions:

- Create an issue on GitHub
- Check the documentation
- Review the API examples

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for version history and updates.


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
