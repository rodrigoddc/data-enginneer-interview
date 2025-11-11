# Senior Data Engineer Interview - 1 Hour Assessment

**Duration:** 60 minutes  
**Difficulty:** Medium  
**Platform:** Online coding platform (any that runs python e.g., HackerRank, LeetCode, or similar)

---

## Instructions

This interview consists of 5 questions designed to evaluate your theoretical knowledge and practical coding skills in data engineering. Please read each question carefully and provide comprehensive answers.

**Important Notes:**
- **Programming Language**: Python is required for all coding questions
- Focus on efficiency and clean code practices
- Handle edge cases and missing data appropriately
- Comment your code to explain your approach
- You have access to the internet for documentation reference
- Use only Python standard library (no external packages like pandas, numpy, etc.)

---

## Part A: Theoretical Questions (20 minutes)

### Question 1: Data Engineering Best Practices (10 minutes)

You are designing a data pipeline for an e-commerce platform that processes millions of transactions daily. The pipeline needs to handle:

- Real-time order processing
- Daily batch analytics
- Data quality monitoring
- Schema evolution over time

**Discuss the following aspects:**

a) **Data Modeling Strategy**: Explain your approach to designing fact and dimension tables. How would you handle slowly changing dimensions (SCDs) for customer data that changes over time?

b) **Kubernetes Deployment Strategies**: You need to deploy a critical data processing service to production. Compare and contrast the following deployment strategies:

- **Rolling Updates**: How does it work and what are its advantages/disadvantages?
- **Blue-Green Deployment**: Explain the process and when to use this approach
- **Canary Deployment**: Describe the implementation and benefits for risk mitigation
- **A/B Testing Deployment**: How does it differ from canary and what are the use cases?

For each strategy, discuss:
- Implementation complexity
- Risk level and rollback capabilities
- Best use cases for data engineering services

c) **Python Code Quality Analysis**: Analyze the following Python code and identify code smells, anti-patterns, and potential issues. Provide specific recommendations for improvement:

```python
import requests
import json
from datetime import datetime

class DataProcessor:
    def __init__(self, api_key):
        self.api_key = api_key
        self.client = requests.Session()
        self.cache = []
        self.processed_data = []
    
    def fetch_data(self, endpoint, params=[]):
        """Fetch data from external API"""
        url = f"https://api.example.com/{endpoint}"
        headers = {"Authorization": f"Bearer {self.api_key}"}
        
        response = self.client.get(url, headers=headers, params=params)
        if response.status_code == 200:
            return response.json()
        return None
    
    def process_batch(self, data_list=[]):
        """Process a batch of data items"""
        for item in data_list:
            if item.get('status') == 'active':
                processed = {
                    'id': item['id'],
                    'processed_at': datetime.now(),
                    'data': item['data']
                }
                self.processed_data.append(processed)
                self.cache.append(item)
        
        return self.processed_data
    
    def get_analytics(self, metric_type='default'):
        """Get analytics for processed data"""
        if metric_type == 'default':
            return len(self.processed_data)
        elif metric_type == 'cache':
            return len(self.cache)
        else:
            return 0
    
    def cleanup(self):
        """Clean up resources"""
        self.client.close()
        self.cache.clear()
        self.processed_data.clear()

# Usage example
processor = DataProcessor("your-api-key")
data = processor.fetch_data("users", params=["active", "premium"])
result = processor.process_batch(data)
print(f"Processed {processor.get_analytics()} items")
```

**Identify and explain:**
- Code smells and anti-patterns
- Potential bugs and runtime issues
- Security concerns
- Performance problems
- Testing challenges
- Maintainability issues

### Question 2: BigQuery Optimization (10 minutes)

Your team is experiencing performance issues with a BigQuery dataset containing 50TB of sales data. The dataset has the following characteristics:

- 2 billion rows of transaction data
- Queries often filter by date ranges and customer segments
- Frequent aggregations by product categories and regions
- Data is partitioned by transaction_date (daily partitions)

**Address the following:**

a) **Clustering vs Partitioning**: Explain the differences between clustering and partitioning in BigQuery. When would you use each, and what are their respective pros and cons?

b) **Optimization Strategy**: Given the query patterns above, design an optimal partitioning and clustering strategy. Justify your choices.

c) **Cost Optimization**: Discuss BigQuery cost optimization techniques, including slot management, query optimization, and storage optimization strategies.

---

## Part B: Coding Exercises (40 minutes)

### Question 3: Customer Spending Analysis (15 minutes)

You are given a CSV file containing customer purchase history. Your task is to analyze customer spending patterns and identify the top spenders.

**Requirements:**
- Calculate the total spending per customer
- Identify customers who made purchases in at least 3 different months
- Rank customers by total spending (descending order)
- Handle missing or invalid data appropriately
- Use only Python standard library (no pandas, numpy, or other external packages)

**Sample Data Structure:**
```csv
customer_id,transaction_id,product_id,amount,transaction_date,category
C001,T001,P001,150.50,2024-01-15,Electronics
C002,T002,P002,75.25,2024-01-16,Clothing
C001,T003,P003,200.00,2024-02-10,Electronics
...
```

**Deliverables:**
1. Code that processes the CSV file
2. Output showing top 10 customers with their total spending and purchase count
3. List of customers who made purchases in at least 3 different months

### Question 4: Data Quality Assessment (15 minutes)

You need to implement a data quality assessment tool for the purchase history dataset.

**Requirements:**
- Identify and count different types of data quality issues:
  - Missing values in critical fields
  - Invalid date formats
  - Negative or zero amounts
  - Duplicate transaction IDs
- Generate a data quality report with issue counts and affected record percentages
- Implement data cleaning functions for each issue type
- Handle edge cases (e.g., future dates, extremely large amounts)

**Deliverables:**
1. Data quality assessment code
2. Quality report showing issue statistics
3. Data cleaning functions with before/after examples

### Question 5: Advanced Analytics Query (10 minutes)

Using the same purchase dataset, implement a complex analytical query using only Python standard library.

**Requirements:**
- Calculate monthly spending trends for each customer
- Identify customers with increasing spending patterns (month-over-month growth)
- Find the most popular product category for each customer
- Calculate customer lifetime value (CLV) using a simple formula: CLV = Average Monthly Spending × 12
- Handle customers with insufficient data gracefully

**Deliverables:**
1. Code implementing the analytical calculations
2. Results showing customers with increasing spending trends
3. Customer lifetime value rankings
4. Most popular categories per customer

---

## Evaluation Criteria

### Theoretical Questions (40% of total score)
- **Depth of Knowledge**: Understanding of data engineering concepts
- **Practical Application**: Ability to apply concepts to real-world scenarios
- **Best Practices**: Knowledge of industry standards and methodologies

### Coding Exercises (60% of total score)
- **Code Quality**: Clean, readable, and well-commented code
- **Efficiency**: Optimal algorithms and data structures
- **Error Handling**: Proper handling of edge cases and missing data
- **Problem Solving**: Logical approach and correct implementation
- **Documentation**: Clear explanations and comments

---

## Submission Guidelines

1. **Theoretical Questions**: Provide detailed written responses
2. **Coding Questions**: Submit executable code with sample outputs
3. **Documentation**: Include comments explaining your approach
4. **Testing**: Provide examples of your code running with the sample data

**Time Management Suggestion:**
- Theoretical questions: 20 minutes
- Question 3: 15 minutes
- Question 4: 15 minutes
- Question 5: 10 minutes

Good luck!
