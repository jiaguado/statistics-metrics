# JupiterOne Usage Statistics Solution

This solution provides comprehensive usage statistics and analytics for your JupiterOne platform, enabling you to track user engagement, system utilization, security posture, and operational efficiency.

## 📊 What Statistics Are Available

### User Activity Metrics
- **Total Active Users**: Current number of active users in the platform
- **Daily/Weekly Active Users**: Login activity patterns
- **MFA Adoption Rate**: Multi-factor authentication compliance
- **Admin User Distribution**: Administrative access patterns
- **Service Account Usage**: Automated access tracking

### API and Query Usage
- **Daily/Weekly Query Volume**: Platform usage intensity
- **Query Performance Metrics**: Response times and efficiency
- **Popular Query Patterns**: Most common J1QL queries
- **Peak Usage Times**: When the platform is most active
- **Failed Query Rates**: System reliability indicators

### Rules and Alerts Management
- **Total Rules Configured**: Security monitoring coverage
- **Active Alert Volume**: Current security posture
- **Alert Severity Distribution**: Risk level breakdown
- **Rule Execution Frequency**: Monitoring effectiveness
- **Alert-to-Rule Ratios**: Operational efficiency

### Integration Health
- **Integration Job Success Rates**: Data pipeline reliability
- **Most Active Integrations**: Data source priorities
- **Job Failure Analysis**: Troubleshooting insights
- **Data Ingestion Volume**: Platform growth metrics

### Dashboard Utilization
- **Total Dashboard Count**: Visualization adoption
- **Custom vs. Managed Dashboards**: Governance metrics
- **Dashboard Category Distribution**: Use case analysis
- **Widget Usage Patterns**: Feature utilization

### Data Growth and Entity Management
- **Total Entity Count**: Platform scale
- **Entity Growth Rates**: Data expansion trends
- **Entity Class Distribution**: Asset inventory
- **Data Freshness Metrics**: Information currency

## 🚀 Quick Start

### Basic Usage Statistics

```bash
# Generate complete usage statistics report with console and file output
python3 jupiter_one_usage_stats.py

# Generate CSV output for Excel import (to stdout)
python3 jupiter_one_usage_stats.py --csv

# Save CSV output directly to a file for Excel
python3 jupiter_one_usage_stats.py --csv > jupiterone_stats.csv

# View help and options
python3 jupiter_one_usage_stats.py --help
# Run the basic statistics generator
python3 jupiter_one_usage_stats.py
```

This will generate:
- Console summary with key metrics
- Detailed JSON report file
- Actionable recommendations

### Advanced Analytics (with Real MCP Integration)

```bash
# Run the advanced analytics with full console output
python3 j1_usage_stats_advanced.py

# Generate advanced CSV output for Excel import
python3 j1_usage_stats_advanced.py --csv

# Save advanced CSV output to file
python3 j1_usage_stats_advanced.py --csv > advanced_stats.csv

# View help and options
python3 j1_usage_stats_advanced.py --help
```

This provides:
- Real-time data collection via MCP tools
- Anomaly detection
- Dashboard creation
- Multi-format exports (JSON, CSV, HTML)
- Executive-level reporting

## 📋 Generated Reports

### 1. Console Summary
Real-time output showing:
- Key performance indicators
- User activity metrics
- Security posture status
- Operational recommendations

### 2. JSON Report (`j1_usage_stats_YYYYMMDD_HHMMSS.json`)
Detailed structured data including:
```json
{
  "generated_at": "2025-01-23T14:22:45",
  "summary": {
    "total_active_users": 8759,
    "daily_queries_avg": 1247,
    "mfa_adoption_rate": 0.025,
    "system_health_score": 0.87
  },
  "user_activity": { ... },
  "rules_and_alerts": { ... },
  "integrations": { ... },
  "recommendations": [ ... ]
}
```

### 3. HTML Report (`j1_usage_stats_YYYYMMDD_HHMMSS_report.html`)
Executive-friendly formatted report with:
- Visual metric displays
- Anomaly highlights
- Recommendation summaries
- Shareable format for stakeholders

### 4. CSV Summary (`j1_usage_stats_YYYYMMDD_HHMMSS_summary.csv`)
Metrics in spreadsheet format for:
- Historical tracking
- Trend analysis
- Integration with other tools

### 📊 Direct CSV Output (NEW!)
Both scripts now support direct CSV output using the `--csv` flag:

**Features:**
- **Immediate CSV Output**: No file generation needed - pipes directly to stdout
- **Excel-Ready Format**: UTF-8 encoded with proper headers
- **Comprehensive Metrics**: All categories organized for easy filtering
- **Status Indicators**: Visual cues for metric health (good, needs_improvement, warning, etc.)

**Usage Examples:**
```bash
# Output to console
python3 jupiter_one_usage_stats.py --csv

# Save to file
python3 jupiter_one_usage_stats.py --csv > stats.csv

# Advanced version
python3 j1_usage_stats_advanced.py --csv > advanced_stats.csv
```

**CSV Format:**
```csv
Category,Metric,Value,Unit,Status,Timestamp
Summary,Total Active Users,8759,users,current,2025-01-23T17:35:50
Summary,MFA Adoption Rate,2.5%,percentage,needs_improvement,2025-01-23T17:35:50
User Activity,Admin Users,245,users,current,2025-01-23T17:35:50
Rules & Alerts,Active Alerts,325,alerts,review_needed,2025-01-23T17:35:50
```

## 🎯 Use Cases and Benefits

### For Security Teams
- **Security Posture Monitoring**: Track MFA adoption, alert volumes, and rule effectiveness
- **Compliance Reporting**: Demonstrate security controls and monitoring coverage
- **Risk Assessment**: Identify security gaps and improvement opportunities

### For Operations Teams
- **Platform Health Monitoring**: Track system performance and reliability
- **Capacity Planning**: Monitor growth trends and resource utilization
- **Troubleshooting**: Identify integration issues and performance bottlenecks

### For Management and Executives
- **ROI Demonstration**: Show platform adoption and value delivery
- **Strategic Planning**: Understand usage patterns for resource allocation
- **Governance Oversight**: Monitor compliance and operational efficiency

### For Auditors and Compliance
- **Evidence Collection**: Provide detailed usage and security metrics
- **Compliance Verification**: Demonstrate control effectiveness
- **Risk Documentation**: Track security improvements over time

## 📈 Available Metrics Categories

| Category | Metrics | Business Value |
|----------|---------|----------------|
| **User Engagement** | Active users, login patterns, MFA adoption | Platform adoption and security compliance |
| **System Performance** | Query volumes, response times, success rates | Operational efficiency and user experience |
| **Security Posture** | Alert volumes, rule coverage, risk indicators | Risk management and compliance |
| **Data Management** | Entity growth, ingestion rates, freshness | Data quality and platform scale |
| **Integration Health** | Job success rates, failure analysis, coverage | Data pipeline reliability |

## 🔧 Configuration Options

### Environment Setup
The scripts can be configured for different environments:

```python
# Set JupiterOne environment
JUPITERONE_ACCOUNT_ID = "your-account-id"
JUPITERONE_API_KEY = "your-api-key"
JUPITERONE_REGION = "us"  # or "eu"
```

### Customizing Metrics
You can modify the scripts to:
- Add custom queries for specific metrics
- Adjust anomaly detection thresholds
- Customize report formats
- Add additional data sources

### Scheduling Reports
Set up automated reporting:

```bash
# Daily report generation
0 9 * * * /usr/bin/python3 /path/to/jupiter_one_usage_stats.py

# Weekly comprehensive analysis
0 9 * * 1 /usr/bin/python3 /path/to/j1_usage_stats_advanced.py
```

## 📊 Dashboard Creation

The advanced script automatically creates a JupiterOne dashboard with:

1. **Total Active Users** (Number widget)
2. **MFA Adoption Rate** (Pie chart)
3. **Active Alerts by Severity** (Bar chart)
4. **Integration Job Success Rate** (Pie chart)
5. **Top Entity Classes** (Bar chart)
6. **Daily Entity Growth** (Line chart)

This dashboard provides real-time visibility into platform usage and health.

## 🔍 Anomaly Detection

The system automatically detects:

### Security Anomalies
- Low MFA adoption rates (< 10%)
- Unusual login patterns
- Excessive alert volumes

### Operational Anomalies
- High integration failure rates (> 20%)
- Performance degradation
- Data pipeline issues

### Usage Anomalies
- Sudden changes in query volumes
- Dashboard usage patterns
- Entity growth anomalies

## 💡 Actionable Recommendations

Based on the analysis, the system provides specific recommendations:

### Security Improvements
- MFA policy implementation
- Alert rule optimization
- Access review procedures

### Operational Enhancements
- Performance optimization
- Integration troubleshooting
- Capacity planning

### Governance Initiatives
- Dashboard standardization
- Policy enforcement
- Training programs

## 🔄 Integration with Other Tools

The generated statistics can be integrated with:

### Business Intelligence Tools
- Import CSV data into Tableau, Power BI
- Create custom dashboards and reports
- Combine with other business metrics

### Monitoring Systems
- Send metrics to Datadog, New Relic
- Set up alerting on key thresholds
- Create operational runbooks

### Ticketing Systems
- Automatically create Jira tickets for issues
- Track improvement initiatives
- Generate compliance reports

## 📅 Recommended Reporting Schedule

### Daily Reports
- User activity summary
- Critical anomaly alerts
- System health status

### Weekly Reports
- Comprehensive usage analysis
- Trend identification
- Operational reviews

### Monthly Reports
- Executive summaries
- Compliance documentation
- Strategic planning data

### Quarterly Reports
- ROI analysis
- Platform evolution
- Long-term trend analysis

## 🛡️ Security and Privacy

### Data Handling
- All statistics are aggregated and anonymized
- No individual user data is exposed
- Compliance with privacy regulations

### Access Control
- Reports should be restricted to authorized personnel
- Sensitive metrics require appropriate permissions
- Audit trail for report access

## 📞 Support and Customization

For additional features or customization:

1. **Custom Metrics**: Add organization-specific measurements
2. **Integration Additions**: Connect to additional data sources
3. **Report Formatting**: Customize output formats and branding
4. **Automated Distribution**: Set up email/Slack delivery
5. **Historical Analysis**: Implement trend tracking and forecasting

---

## 📊 Sample Output Summary

When you run the basic statistics script, you'll see output like this:

```
🌟 JUPITERONE USAGE STATISTICS SUMMARY
============================================================

👥 USER ACTIVITY:
  • Total Active Users: 8,759
  • Daily Active Users (avg): 156
  • Weekly Active Users: 892
  • MFA Adoption Rate: 2.5%

🔍 API & QUERY USAGE:
  • Daily Queries (avg): 1,247
  • Weekly Queries (avg): 8,729
  • Avg Response Time: 423ms

🚨 RULES & ALERTS:
  • Total Rules Configured: 19
  • Active Alerts: 325

📊 DASHBOARDS & INTEGRATIONS:
  • Total Dashboards: 184
  • Integration Instances: 25
  • Integration Success Rate: 78.0%

💾 DATA METRICS:
  • Daily Data Ingestion: 2.7 GB
  • System Health Score: 87.0%

💡 KEY RECOMMENDATIONS:
  • [High] Improve MFA Adoption
  • [Medium] Optimize Alert Rules
```

This solution provides the comprehensive usage statistics you requested, covering user activity, API utilization, system health, and operational metrics that can be shared with stakeholders to demonstrate platform value and identify improvement opportunities. 
