# Routes

## API Endpoints

### `users`
+ `POST /api/users` - sign up

### `sessions`
+ `POST /api/session` - creates a new session
+ `DELETE /api/session` - destroys the current session

### `courses`
+ `GET /api/courses` - course index
+ `GET /api/courses/:id` - returns course
+ `POST /api/courses` - creates a course
+ `PATCH /api/courses/:id` - edit a course
+ `DELETE /api/courses/:id` - remove a course

### `quizzes`

#### `by course`
+ `GET /api/courses/:courseId/quizzes` - quiz index for a course (maybe don't need this)
+ `GET /api/courses/:courseId/quizzes/:quizId` - quiz show under course
+ `POST /api/courses/:courseId/quizzes` - create a new quiz
+ `PATCH /api/courses/:courseId/quizzes/:quizId` - edit quiz
+ `DELETE /api/courses/:courseId/quizzes/:quizId` - delete quiz

#### `by subject`
+ `GET /api/subjects/:subjectId/quizzes` - quiz index for a subject (maybe don't need this)
+ `GET /api/subjects/:subjectId/quizzes/:quizId` - quiz show under course
+ `POST /api/subjects/:subjectId/quizzes` - create a new quiz
+ `PATCH /api/subjects/:subjectId/quizzes/:quizId` - edit quiz
+ `DELETE /api/subjects/:subjectId/quizzes/:quizId` - delete quiz

### `subjects`
+ `GET /api/subjects` - index
+ `GET /api/subjects/:id` - subject show (and associated quizzes)
+ `POST /api/subjects` - create new subject
+ `PATCH /api/subjects/:id` - edit a subject
+ `DELETE /api/subjects/:id` -delete a subject (protect this one)

### `questions`
all the shit nested under quizzes

### `question attempt, quiz questions`
normal routes, not nested