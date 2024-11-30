# **`Ajax` Class Documentation**

### **Description**
The `Ajax` class provides a utility for making AJAX requests using the `Fetch` API. It supports `GET`, `POST`, `PUT`, and `DELETE` methods and is designed to handle JSON data by default.

---

### **Methods**

#### **`get`**
Performs a `GET` request.

- **Parameters:**
  - `url` (`string`): The URL to send the GET request to.
  - `headers` (`Record<string, string>` - Optional): Additional headers to include in the request.

- **Returns:** A `Promise` resolving to the JSON response of type `T`.

- **Example:**
  ```typescript
  interface User {
      id: number;
      name: string;
  }

  Ajax.get<User[]>('https://api.example.com/users')
      .then((users) => console.log(users))
      .catch((error) => console.error(error));
  ```

---

#### **`post`**
Performs a `POST` request.

- **Parameters:**
  - `url` (`string`): The URL to send the POST request to.
  - `data` (`D`): The data to send in the body of the request.
  - `headers` (`Record<string, string>` - Optional): Additional headers to include in the request.

- **Returns:** A `Promise` resolving to the JSON response of type `T`.

- **Example:**
  ```typescript
  interface CreateUserRequest {
      name: string;
      email: string;
  }

  interface CreateUserResponse {
      id: number;
      name: string;
      email: string;
  }

  const user: CreateUserRequest = { name: 'Alice', email: 'alice@example.com' };

  Ajax.post<CreateUserResponse, CreateUserRequest>('https://api.example.com/users', user)
      .then((response) => console.log(response))
      .catch((error) => console.error(error));
  ```

---

#### **`put`**
Performs a `PUT` request.

- **Parameters:**
  - `url` (`string`): The URL to send the PUT request to.
  - `data` (`D`): The data to send in the body of the request.
  - `headers` (`Record<string, string>` - Optional): Additional headers to include in the request.

- **Returns:** A `Promise` resolving to the JSON response of type `T`.

- **Example:**
  ```typescript
  interface UpdateUserRequest {
      name: string;
  }

  interface UpdateUserResponse {
      id: number;
      name: string;
  }

  const updatedUser: UpdateUserRequest = { name: 'Alice Updated' };

  Ajax.put<UpdateUserResponse, UpdateUserRequest>('https://api.example.com/users/1', updatedUser)
      .then((response) => console.log(response))
      .catch((error) => console.error(error));
  ```

---

#### **`delete`**
Performs a `DELETE` request.

- **Parameters:**
  - `url` (`string`): The URL to send the DELETE request to.
  - `headers` (`Record<string, string>` - Optional): Additional headers to include in the request.

- **Returns:** A `Promise` resolving to the JSON response of type `T`.

- **Example:**
  ```typescript
  interface DeleteUserResponse {
      success: boolean;
  }

  Ajax.delete<DeleteUserResponse>('https://api.example.com/users/1')
      .then((response) => console.log(response))
      .catch((error) => console.error(error));
  ```

---

#### **`request` (Private)**
A helper method for making AJAX requests.

- **Parameters:**
  - `url` (`string`): The URL to send the request to.
  - `method` (`'GET' | 'POST' | 'PUT' | 'DELETE'`): The HTTP method to use.
  - `data` (`D` - Optional): The data to send in the body of the request (for POST/PUT).
  - `headers` (`Record<string, string>` - Optional): Additional headers to include in the request.

- **Returns:** A `Promise` resolving to the JSON response of type `T`.

---

### **Error Handling**
All methods throw an error if the request fails or if the response cannot be parsed as JSON. Errors include detailed context, such as the URL, HTTP method, and server response.

- **Example Error Message:**
  ```
  Error 404 (Not Found): Resource not found
  ```

---

### **Features**
- Fully typed for request and response payloads.
- Uses `JSON` for both request bodies and responses by default.
- Supports custom headers for all methods.
- Provides consistent error messages for easier debugging.

---

### **Example Usage**
```typescript
// Define interfaces for type safety
interface Todo {
    id: number;
    title: string;
    completed: boolean;
}

// GET request
Ajax.get<Todo[]>('https://jsonplaceholder.typicode.com/todos')
    .then((todos) => console.log(todos))
    .catch((error) => console.error('GET Error:', error));

// POST request
const newTodo = { title: 'Learn TypeScript', completed: false };

Ajax.post<Todo, typeof newTodo>('https://jsonplaceholder.typicode.com/todos', newTodo)
    .then((todo) => console.log(todo))
    .catch((error) => console.error('POST Error:', error));

// PUT request
const updatedTodo = { title: 'Learn TypeScript and Ajax', completed: true };

Ajax.put<Todo, typeof updatedTodo>('https://jsonplaceholder.typicode.com/todos/1', updatedTodo)
    .then((todo) => console.log(todo))
    .catch((error) => console.error('PUT Error:', error));

// DELETE request
Ajax.delete<void>('https://jsonplaceholder.typicode.com/todos/1')
    .then(() => console.log('Deleted successfully'))
    .catch((error) => console.error('DELETE Error:', error));
```

---

### **Key Advantages**
1. **Typed Responses**: Strongly typed return values using generics (`Promise<T>`).
2. **Extensibility**: Easily add support for more HTTP methods if needed.
3. **Error Context**: Provides detailed error messages for easier debugging.