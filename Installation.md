### Prerequisites

- Python (3.8 or higher)
- pip (Python package installer)
- Git

### Steps

1. clone or download the code from Github  
```git clone https://github.com/nanokwok/ku-polls.git```  
2. change directory to the project root  
```cd ku-polls```
3. install dependencies  
```pip install -r requirements.txt```
4. run migrations  
```python manage.py migrate```
5. run server
```python manage.py runserver```
6. Open a web browser and go to `http://127.0.0.1:8000/polls` to view the application