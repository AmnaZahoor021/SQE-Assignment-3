# Task 6: Performance Testing Report

## 1. Introduction
Performance testing was performed on the Student Management System API using Apache JMeter to evaluate its behavior under different numbers of concurrent users.

## 2. Objectives
- Measure API response time.
- Measure throughput.
- Check the error percentage.
- Compare performance under 5 and 20 concurrent users.

## 3. Testing Environment
- Tool: Apache JMeter
- Application: Student Management System
- Server: Localhost (127.0.0.1)
- Endpoint: GET /api/students
- Test 1: 5 concurrent users
- Test 2: 20 concurrent users

## 4. Performance Test Results

| Metric | 5 Users | 20 Users |
|---|---:|---:|
| Total Requests | 50 | 200 |
| Average Response Time | 3 ms | 3 ms |
| Minimum Response Time | 1 ms | 2 ms |
| Maximum Response Time | 20 ms | 20 ms |
| Throughput | 6.2 requests/sec | 20.9 requests/sec |
| Error Percentage | 0% | 0% |

## 5. Result Analysis
The 5-user test completed 50 requests successfully with no errors.

The 20-user test completed 200 requests successfully with no errors.

The average response time remained 3 ms in both tests. Throughput increased from 6.2 to 20.9 requests per second when the number of concurrent users increased from 5 to 20.

These results show that the API handled both tested loads successfully.

## 6. Conclusion
Apache JMeter was used to evaluate the Student Management System API under two different user loads. Both tests completed with a 0% error rate and an average response time of 3 ms.

The results indicate that the API performed successfully under the tested conditions.

## 7. Evidence
The evidence folder contains:
- JMeter Summary Report for 5 users.
- JMeter Summary Report for 20 users.
- Four screenshots of the HTML performance dashboards.

## 8. Result Files
- results/results-5-users.jtl
- results/results-20-users.jtl
- results/report-5-users-final/
- results/report-20-users/
