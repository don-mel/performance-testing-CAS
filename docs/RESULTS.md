# Results & Analysis Guide

## Result Files

Test results are saved in `jmeter/reports/` in multiple formats:

- **`.jtl`** - Raw results in CSV format
- **`.html`** - Interactive HTML report
- **`.log`** - JMeter execution log

## Key Metrics

### Response Times

- **Min**: Fastest response time
- **Max**: Slowest response time
- **Mean**: Average response time
- **Median (P50)**: Middle value
- **P95**: 95% of requests completed within this time
- **P99**: 99% of requests completed within this time

**Target**: Mean < 200ms, P95 < 500ms

### Throughput

Requests successfully processed per second.

- **Target**: > 100 req/sec
- **Baseline**: Compare against previous runs
- **Trends**: Decreasing throughput = issue

### Error Rate

Percentage of failed requests.

- **Acceptable**: < 1%
- **Warning**: 1-5%
- **Critical**: > 5%

## Analysis Workflow

### 1. Compare Against Baseline

```bash
# Store baseline
cp jmeter/reports/api-results.jtl jmeter/reports/baseline-api-results.jtl

# Run new test
bash scripts/run-tests.sh --test api
```

### 2. Identify Performance Regressions

Look for:
- Response time increases > 10%
- Throughput decreases > 5%
- Error rate increases > 0.5%

### 3. Resource Utilization

Check system resources during testing:

```bash
# macOS/Linux
top

# Windows
Get-Process | Sort-Object CPU | Select -First 10
```

**Expected usage:**
- CPU: 40-60% under load
- Memory: 70-80% utilized
- Disk I/O: Spikes during test start

## Common Issues & Solutions

### High Response Times

**Causes:**
- Server overload
- Database performance issues
- Network latency
- Resource constraints

**Solutions:**
1. Check server resource utilization
2. Review database query performance
3. Test with reduced load
4. Check network latency: `ping server-host`
5. Review application logs

### High Error Rate

**Causes:**
- Server not responding properly
- Incorrect test configuration
- Authentication issues
- Invalid endpoints

**Solutions:**
1. Verify server is running: `curl -I http://server:port`
2. Check credentials in test plan
3. Review error messages in results
4. Test endpoints manually
5. Check server logs

### Inconsistent Results

**Causes:**
- Variable system load
- Network variability
- Server state changes

**Solutions:**
1. Run tests multiple times (at least 3)
2. Average the results
3. Identify outliers
4. Keep system consistent
5. Use dedicated test environment

## Reporting

### Sample Report Format

```markdown
## Performance Test Report

**Date**: 2026-05-21
**Test Plan**: API Load Test
**Duration**: 17 minutes
**Concurrent Users**: 100

### Results

| Metric | Value | Status |
|--------|-------|--------|
| Avg Response Time | 185ms | ✓ Pass |
| P95 Response Time | 420ms | ✓ Pass |
| Error Rate | 0.2% | ✓ Pass |
| Throughput | 150 req/sec | ✓ Pass |

### Recommendations

1. Continue monitoring performance
2. Investigate response time trend
3. Plan capacity upgrade if needed
```

## Continuous Monitoring

### GitHub Actions Integration

Automatic performance tests run:
- On every push to main
- Daily at 2 AM UTC
- Results archived for trend analysis

### Set Up Alerts

Create GitHub Issue on performance regression

## Best Practices

1. **Run tests regularly** - Weekly or bi-weekly
2. **Compare to baseline** - Track progress
3. **Archive results** - Historical comparison
4. **Document changes** - Test plan modifications
5. **Review trends** - Don't focus on single runs
6. **Share findings** - Team communication
7. **Take action** - Address issues proactively
