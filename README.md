# Performance Testing - CAS

A comprehensive performance testing project for the CAS system using Apache JMeter.

## Project Overview

This project contains performance and load tests for the CAS application, covering:
- **API Performance**: Response times, throughput, and load testing
- **Frontend Load Times**: Page load and rendering performance  
- **Database Performance**: Query performance and connection pooling

## Quick Start

### Prerequisites
- Java 11+
- JMeter 5.5+
- Docker & Docker Compose (optional)

### Installation

1. Clone the repository:
```bash
git clone https://github.com/don-mel/performance-testing-CAS.git
cd performance-testing-CAS
```

2. Install dependencies (if not using Docker):
```bash
# macOS
brew install openjdk@11
brew install jmeter

# Ubuntu/Debian
sudo apt-get install openjdk-11-jdk
# Download JMeter from: https://jmeter.apache.org/download_jmeter.cgi
```

### Running Tests

#### Local Execution
```bash
./scripts/run-tests.sh --test all
```

#### Docker Execution
```bash
docker-compose up
```

## Test Plans

### 1. API Load Test
- **Target**: REST API endpoints
- **Concurrent Users**: 100
- **Duration**: 17 minutes
- **Metrics**: Response time, throughput, error rate

### 2. Frontend Load Test  
- **Target**: Web application pages
- **Concurrent Users**: 50
- **Duration**: 15 minutes
- **Metrics**: Page load time, resource loading

### 3. Database Performance Test
- **Target**: Database queries
- **Concurrent Connections**: 25
- **Duration**: 12 minutes
- **Metrics**: Query response time, connection pool utilization

## Performance Thresholds

- **API Response Time**: < 500ms (95th percentile)
- **Error Rate**: < 1%
- **Throughput**: > 100 requests/second
- **Page Load Time**: < 3 seconds

## Configuration

Edit `jmeter/config/jmeter.properties`:

```properties
server.host=your-server.com
server.port=8080
server.protocol=http
```

## CI/CD Integration

This project includes GitHub Actions workflows that:
- Run performance tests on every push
- Generate HTML reports
- Archive results for trend analysis
- Notify on performance regressions
- Run scheduled daily tests at 2 AM UTC

## Project Structure

```
performance-testing-CAS/
├── jmeter/
│   ├── test-plans/          # JMeter test plans (.jmx)
│   ├── config/              # Configuration files
│   └── reports/             # Test results
├── scripts/                 # Test execution scripts
├── docs/                    # Documentation
├── .github/workflows/       # CI/CD workflows
├── Dockerfile               # Container image
└── docker-compose.yml       # Docker Compose
```

## Documentation

- [Setup Guide](docs/SETUP.md) - Detailed installation and configuration
- [Test Plans](docs/TEST-PLANS.md) - In-depth test plan documentation
- [Results & Analysis](docs/RESULTS.md) - How to analyze results

## Usage Examples

Run all tests:
```bash
./scripts/run-tests.sh --test all
```

Run API tests only:
```bash
./scripts/run-tests.sh --test api
```

Run with custom thread count:
```bash
./scripts/run-tests.sh --test api --threads 200
```

Generate HTML report:
```bash
./scripts/generate-report.sh
```

## Monitoring & Alerts

Performance test results are tracked over time. Alerts trigger when:
- Response times exceed thresholds
- Error rate increases beyond 1%
- Throughput drops below expected levels

## Contributing

1. Create a new test plan in `jmeter/test-plans/`
2. Add test data to `jmeter/config/test-data.csv` if needed
3. Update documentation
4. Submit a pull request

## Best Practices

- Always run tests in a staging environment first
- Document test parameters and expected results
- Review results for trends, not just individual runs
- Keep test data realistic and up-to-date
- Archive reports for historical comparison

## Support

For issues or questions, create an issue in the repository.

---

**Last Updated**: May 21, 2026  
**Maintainer**: don-mel
