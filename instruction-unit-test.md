# Unit Test Generation Guideline (AI-Optimized)

Follow these rules to generate Go unit tests that are easy to maintain and scale:

1. **Use Table-Driven Tests**: Define all test cases as a slice of structs. Each struct represents a scenario, with fields for inputs, expected outputs, and a `name` for the case.

2. **Single Loop for All Cases**: Do not write a separate `t.Run` for each test. Instead, use a single `for` loop to iterate through the test cases and call `t.Run(tt.name, ...)` inside the loop.

3. **Self-Contained Test Case Structs**: Each test case struct must include:
   - All input arguments
   - All expected outputs (including errors)
   - A descriptive `name` field
   - Any mock setup data needed for that case

4. **Mocking and Dependencies**: Set up all mocks and dependencies inside the loop, using the data from the current test case struct.
   - mocking file from generate by "mockery" - mock are generate at /tests/mocks
   - if doesn't have mock file try run this command - "mockery --all --keeptree --case snake --output ./tests/mocks" 
   - try to import mock dependency from /tests/mocks

5. **Assertions**: Use assertion libraries (e.g., `testify/assert`) for checking results and errors. Do not use manual `if` statements for assertions.

6. **DRY Principle**: Reuse setup and assertion code within the loop. Avoid code duplication between test cases.


7. **Example Patterns**:

### Service Layer Example

```go
import mock "{package_path}/tests/mocks/repository"

func Test_SomeFunction(t *testing.T) {
	tests := []struct {
		name    string
		input   int
        setupMocks func(*mock.FirstRepository, *mock.SecondRepository)
		want    int
		wantErr error
        skip bool
	}{
		{
			name:    "success",
			input:   1,
			setupMocks:    func(f *mock.FirstRepository, s *mock.SecondRepository) {
                f.On("SomeFunctionInFirstRepository", mock.Anything).Return(nil)
                s.On("SomeFunctionInSeconfRepository", mock.Anything).Return(nil)
            },
			want:    2,
			wantErr: nil,
            skip false
		},
		// ... more cases
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
            if tt.skip {
				t.Skip()
			}
			// Setup mocks using tt.setUpMock
            first := new(mock.FirstRepository)
            second := new(mock.SecondRepository)
            tt.setupMocks(first, second)
			// Call the function under test with tt.input
			// Use assert.Equal, assert.Error, etc. to check results
		})
	}
}
```

### Handler Layer Example

Handler tests often need to assert on HTTP responses. Use a similar table-driven approach, but include fields for the HTTP request, expected response body (e.g., `wantResp`), and status code. Example:

```go
import mock "{package_path}/tests/mocks/service"

func Test_Handler_CreateSymbol(t *testing.T) {
	type args struct {
		pathParams struct{ MarketSegment string }
		bodyParam  *strings.Reader
	}
	
	tests := []struct {
		name                   string
		args                   args
        setupMocks             func(s *mock.ServiceA)
		wantResp               string
		wantStatusCode         int
        skip                   bool
	}{
		{
			name: "Success || normal case",
			args: args{
				pathParams: struct{ MarketSegment string }{MarketSegment: "spot"},
				bodyParam: strings.NewReader(`{"pairing_id":911,"name":"BTC coin"}`),
			},
			setupMocks: func(s *mock.ServiceA){
                s.On("SomeFunctionInServiceA", mock.Anything).Return(nil)
            },
			wantResp: `
                {
                "data": {
                    "symbol_id":"abc001",
                    "name":"BTC coin"
                }
                }`
            ,
			wantStatusCode: http.StatusOK,
		},
		// ... more cases
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
            if tt.skip {
				t.Skip()
			}
			// Setup HTTP test context, mocks, and dependencies using tt.args
            // Setup Mock
            serviceA := new(mock.ServiceA)
            tt.setupMocks(serviceA)
			// Call the handler
			// Use assert.JSONEq(t, tt.wantResp, res.Body.String())
			// Use assert.Equal(t, tt.wantStatusCode, res.Code)
		})
	}
}
```

**Summary:**
- Always use a single loop for all test cases.
- Each test case struct must be self-contained.
- Use assertion libraries for all checks.
- Set up mocks and dependencies per test case.