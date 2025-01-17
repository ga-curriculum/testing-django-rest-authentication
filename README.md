# Testing Django REST Authentication

### Lesson Objectives

- Set up a proper testing environment with virtual environments and required dependencies
- Understand the Django test directory structure and file organization
- Master comprehensive authentication testing using Django REST Framework's `APITestCase`
- Learn to implement thorough test coverage for JWT authentication flows

### Setting Up the Testing Environment (10 minutes)

Before diving into the authentication testing implementation, we need to properly configure our development environment.
In Django development, isolating project dependencies is crucial for maintaining consistent test environments. We'll
start by activating our virtual environment, which creates an isolated Python environment for our project.

Let's begin with the environment setup:

```text
# On Unix/MacOS
source venv/bin/activate

# On Windows
.\venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Create test directory structure
mkdir main_app/tests
touch cats_app/tests/__init__.py
touch cats_app/tests/test_auth.py
```

### Understanding the Test Structure (15 minutes)

When testing Django REST Framework authentication, we organize our tests in a way that mirrors the authentication flow a
user would experience. The test file structure follows Django's convention of using the `APITestCase` class, which
provides specialized testing capabilities for REST APIs. Let's examine our base test class:

```python
from django.urls import reverse
from rest_framework.test import APITestCase, APIClient
from rest_framework import status
from django.contrib.auth import get_user_model

User = get_user_model()


class AuthenticationTests(APITestCase):
    def setUp(self):
        """Set up test client and create test user"""
        self.client = APIClient()
        self.test_user = User.objects.create_user(
            username='testuser',
            email='test@example.com',
            password='testpass123'
        )
        self.register_url = reverse('register')
        self.login_url = reverse('login')
        self.token_refresh_url = reverse('token_refresh')

```

The `setUp` method is fundamental to our testing strategy. Every test method needs a fresh environment to ensure
accurate results. When the `setUp` method runs before each test, it creates a new `APIClient` instance. This client
simulates HTTP requests to our API endpoints, allowing us to test how our authentication system responds to different
scenarios. We also create a test user that serves as our baseline for authentication tests. The use of `reverse()` for
URLs is particularly important as it maintains test reliability even if URL patterns change in the future.

### Testing `User` Registration (15 minutes)

The registration process is often the first interaction a user has with your authentication system. Our registration
tests need to verify both successful and failed attempts:

```python
    def test_user_registration_success(self):
        """Test successful user registration"""
        data = {
            'username': 'newuser',
            'email': 'newuser@example.com',
            'password': 'newpass123'
        }
        response = self.client.post(self.register_url, data, format='json')

        self.assertEqual(response.status_code, status.HTTP_200_OK)  # Changed from 201 to 200
        self.assertIn('access', response.data)  # Changed from 'token' to 'access'
        self.assertIn('refresh', response.data)
        self.assertIn('user', response.data)
        self.assertTrue(User.objects.filter(username='newuser').exists())
```

The registration success test simulates a new user signing up for our application. When testing registration, we're not
just verifying that a user can be created - we're ensuring that the entire registration flow works as expected. The test
sends a POST request with user data and verifies multiple aspects of the response. We check for the correct HTTP status
code (200 OK), which indicates successful registration. More importantly, we verify that the response includes both
access and refresh tokens, which are crucial for JWT authentication. The test also confirms that the user was actually
created in the database, ensuring that our registration process properly persists user data.

```python
     def test_user_registration_invalid_data(self):
        """Test user registration with invalid data"""
        # Test missing required fields
        data = {'username': 'incomplete'}
        response = self.client.post(self.register_url, data, format='json')
        self.assertEqual(response.status_code, status.HTTP_400_BAD_REQUEST)
```

Testing invalid registration scenarios is equally important. This test verifies that our API properly handles and
rejects incomplete or invalid registration data. When a client sends insufficient information, our API should respond
with a 400 Bad Request status code. This helps ensure our application maintains data integrity and provides clear
feedback to users when registration fails.

### Testing User Authentication (15 minutes)

After registration, we need to ensure users can successfully log in and receive authentication tokens:

```python
    def test_user_login_success(self):
        """Test successful user login"""
        data = {
            'username': 'testuser',
            'password': 'testpass123'
        }
        response = self.client.post(self.login_url, data, format='json')

        self.assertEqual(response.status_code, status.HTTP_200_OK)
        self.assertIn('access', response.data)
        self.assertIn('refresh', response.data)
        self.assertIn('user', response.data)
```

The login test verifies the core authentication functionality. When users provide valid credentials, they should receive
both access and refresh tokens. The access token is used for immediate authentication, while the refresh token allows
users to obtain new access tokens without re-entering their credentials. This implementation follows JWT best practices,
where access tokens have a shorter lifespan for security, while refresh tokens last longer for user convenience.

```python
    def test_user_login_invalid_credentials(self):
        """Test login with invalid credentials"""
        data = {
            'username': 'testuser',
            'password': 'wrongpass'
        }
        response = self.client.post(self.login_url, data, format='json')
        self.assertEqual(response.status_code, status.HTTP_401_UNAUTHORIZED)
```

Security testing is crucial for authentication systems. This test ensures that invalid credentials are properly
rejected. When incorrect credentials are provided, the API must respond with a 401 Unauthorized status code. This helps
prevent unauthorized access and provides appropriate feedback to users attempting to log in.

### Testing Token Refresh Functionality (15 minutes)

JWT authentication requires proper token refresh handling to maintain user sessions:

```python
    def test_token_refresh(self):
        """Test token refresh functionality"""
        # First, get a token pair by logging in
        login_data = {
            'username': 'testuser',
            'password': 'testpass123'
        }
        login_response = self.client.post(self.login_url, login_data, format='json')

        # Set the authentication header
        self.client.credentials(HTTP_AUTHORIZATION=f'Bearer {login_response.data["access"]}')

        # Test token refresh
        response = self.client.get(self.token_refresh_url)  # Changed from POST to GET

        self.assertEqual(response.status_code, status.HTTP_200_OK)
        self.assertIn('access', response.data)
        self.assertIn('refresh', response.data)
        self.assertIn('user', response.data)
```

Token refresh testing is essential for maintaining secure, long-term user sessions. This test simulates the complete
token refresh flow: first obtaining tokens through login, then using those tokens to request a refresh. We verify that
the refresh endpoint returns new tokens while maintaining the user's authenticated session. This process is crucial for
applications that need to maintain user sessions beyond the initial access token's expiration.

### Exercise: Testing Invalid Token Refresh in Django REST Framework (20 minutes)

Your task is to implement a test method that verifies how your authentication system handles invalid token refresh
attempts. This test should ensure that your application properly rejects requests with invalid tokens.

**Task Description**

- Add a new test method called `test_token_refresh_invalid_token` to the existing `AuthenticationTests` class. This
  method should verify that when an invalid token is used to request a refresh, the system responds with a 401
  Unauthorized status code.

**Expected Solution**

The test should:

- Set an invalid token in the request headers
- Attempt to refresh the token
- Verify that the response has a 401 status code

Think about:

- Why is testing invalid token scenarios important?
- What other invalid token scenarios might you want to test?
- How does this test contribute to the security of your application?

### Testing Protected Endpoints (15 minutes)

Finally, we need to verify that our authentication system properly protects restricted endpoints:

```python
    def test_authentication_required_endpoints(self):
        """Test endpoints that require authentication"""
        # Try accessing protected endpoint without authentication
        cats_url = reverse('cat-list')
        response = self.client.get(cats_url)
        self.assertEqual(response.status_code, status.HTTP_401_UNAUTHORIZED)

        # Login and try again
        login_data = {
            'username': 'testuser',
            'password': 'testpass123'
        }
        login_response = self.client.post(self.login_url, login_data, format='json')
        token = login_response.data['access']

        # Add token to request header
        self.client.credentials(HTTP_AUTHORIZATION=f'Bearer {token}')
        response = self.client.get(cats_url)
        self.assertEqual(response.status_code, status.HTTP_200_OK)
```

Testing protected endpoints verifies that our authentication middleware correctly guards restricted resources. This test
demonstrates both unauthorized and authorized access attempts to protected endpoints. We first confirm that
unauthenticated requests are rejected, then verify that properly authenticated requests are allowed. This ensures our
API's security layer is functioning correctly.

### Test Cleanup and Maintenance (5 minutes)

Proper test cleanup is crucial for maintaining test isolation:

```python
    def tearDown(self):
        """Clean up after each test"""
        self.client.credentials()
```

The `tearDown` method runs after each test, ensuring that authentication credentials don't leak between tests. This is
crucial for test isolation and prevents false positives or negatives in our test results. By clearing credentials after
each test, we ensure that each test starts with a clean slate.

### Running the Tests (5 minutes)

To execute our test suite:

```text
python manage.py test main_app.tests -v 2
```

This command runs our authentication tests with verbose output, providing detailed information about each test's
execution and results. The `-v 2` flag enables verbose output, which is valuable for debugging and understanding test
behavior.

### Summary (5 minutes)

This comprehensive authentication testing suite ensures robust security and proper functionality of your Django REST
Framework application's authentication system. The tests cover the complete authentication lifecycle, from user
registration through protected resource access. By implementing these tests, you create a strong foundation for
maintaining authentication security and reliability in your application.

The systematic approach to testing authentication ensures that your application handles user authentication securely and
reliably. Regular execution of these tests, especially as part of your continuous integration pipeline, helps catch
authentication-related issues early in the development process. Remember that authentication testing is not a one-time
task but an ongoing process that should evolve with your application's security requirements.


