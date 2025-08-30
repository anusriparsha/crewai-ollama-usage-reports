Here are the test cases for each authentication service and agent-based task, covering all response codes.

**Authentication Service Test Cases**

1. **Test Case 1: Valid credentials**
	* Request:
```http
POST /login HTTP/1.1
Content-Type: application/json

{
    "username": "admin",
    "password": "password123"
}
```
	* Expected Response Code: 200
	* Expected Output: Login successful (e.g., "Login successful. You are now logged in.")

2. **Test Case 2: Invalid credentials**
	* Request:
```http
POST /login HTTP/1.1
Content-Type: application/json

{
    "username": "admin",
    "password": "wrongpassword"
}
```
	* Expected Response Code: 401
	* Expected Output: Authentication failed (e.g., "Invalid username or password")

3. **Test Case 3: Missing credentials**
	* Request:
```http
POST /login HTTP/1.1
Content-Type: application/json

{
    "username": ""
}
```
	* Expected Response Code: 400
	* Expected Output: Username or password is missing (e.g., "Username and password are required to log in")

**Agent-based Task Test Cases**

### Researcher task (Find the 3 most important AI trends in 2025 with short explanations)

1. **Test Case 1.1: Valid input**
	* Request:
```http
POST /researcher/task HTTP/1.1
Content-Type: application/json

{
    "task_id": 0,
    "input": [
        {
            "name": "AI Trend 1",
            "description": "Short explanation of AI Trend 1"
        },
        {
            "name": "AI Trend 2",
            "description": "Short explanation of AI Trend 2"
        },
        {
            "name": "AI Trend 3",
            "description": "Short explanation of AI Trend 3"
        }
    ]
}
```
	* Expected Response Code: 200
	* Expected Output: A bullet-point list of 3 AI trends in 2025 with a 2-3 line explanation for each.

2. **Test Case 1.2: Invalid input**
	* Request:
```http
POST /researcher/task HTTP/1.1
Content-Type: application/json

{
    "task_id": 0,
    "input": []
}
```
	* Expected Response Code: 400
	* Expected Output: Invalid input format (e.g., "Invalid input format. Please provide at least one AI trend.")

### Writer task (Write a structured report summarizing these trends for a beginner audience)

1. **Test Case 2.1: Valid input**
	* Request:
```http
POST /writer/task HTTP/1.1
Content-Type: application/json

{
    "task_id": 1,
    "input": {
        "trends": [
            {
                "name": "AI Trend 1",
                "description": "Short explanation of AI Trend 1"
            },
            {
                "name": "AI Trend 2",
                "description": "Short explanation of AI Trend 2"
            },
            {
                "name": "AI Trend 3",
                "description": "Short explanation of AI Trend 3"
            }
        ]
    }
}
```
	* Expected Response Code: 200
	* Expected Output: A clear, well-written summary report of AI trends in 2025.

2. **Test Case 2.2: Invalid input**
	* Request:
```http
POST /writer/task HTTP/1.1
Content-Type: application/json

{
    "task_id": 1,
    "input": {
        "trends": []
    }
}
```
	* Expected Response Code: 400
	* Expected Output: Report cannot be generated due to missing information (e.g., "Report cannot be generated without AI trends.")