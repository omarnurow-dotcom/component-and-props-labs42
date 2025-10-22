# TODO: Fix Failing Tests for Controlled Components

- [x] Edit TwitterMessage.js: Add state { message: '' }, handleChange method to update state, set value={this.state.message} on input, display remaining characters (maxChars - message.length).
- [x] Edit LoginForm.js: Add state { username: '', password: '' }, handleChange method for both inputs, handleSubmit method to preventDefault, check if both fields non-empty, call this.props.handleLogin({ username, password }).
- [ ] Run tests to verify all pass.
