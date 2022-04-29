## Getting Started

This section describes codes the application will create.

### Simplest function
In C language, the simplest methos interface is like below:
<pre><code>void SampleFunction(void)</code></pre>
The methos above has no argument and does not return any value.
The stub method created by CStubMk is ...
<pre><code>void SampleFunction(void)
{
	SampleFunction_called_count++;
}
</code></pre>
The variable to store the function called count is declared as...
<pre><code>long SampleFunction_called_count;</code></pre>

### Argument
When the target function has one or more argument, buffers to store each values are declared.
And the argument values will be set into the buffers in stub method.
In a case that the argument name is "argument" and data type is "int", the buffer is as follows.
<pre><code>int SampleFunction_argument[SAMPLEFUNCTION_BUFF_SIZE_1];</code></pre>
And the stub method is
<pre><code>void SampleFunction(int argument)
{
	SampleFunction_argument[SampleFunction_called_count] = argument;
	
	SampleFunction_called_count++;
}
</code></pre>
### Single pointer argument
When the target function has argument with singple pointer, there is possibility that the function returns value via pointer.
So buffers to store value and the size of data to return via pointer are needed in addition.
These buffers are as follows when the arugment name is "argument" and the data type is "int":
<pre><code>int SampleFunction_argument_value[SAMPLEFUNCTION_BUFF_SIZE_1][SAMPLEFUNCTION_BUFF_SIZE_2];
long SampleFunction_argument_value_size[SAMPLEFUNCTION_BUFF_SIZE_1];</code></pre>
The stub method is as follows:
<pre><code>void SampleFunction(int* argument)
{
	SampleFunction_argument[SampleFunction_called_count] = argument;
	for (int index = 0; index < SampleFunction_argument_value_size[SampleFunction_called_count]; index++) {
		*(argument + index) = SampleFunction_argument_value[SampleFunction_called_count][index];
	}
	
	SampleFunction_called_count++;
}
</code></pre>
If the access direction of pointer is only input, the value
<pre><code>SampleFunction_argument_value_size[n]</code></pre>
should be set to "0" in test driver because the value in the "size" buffer is initialized by 1.

### Double pointer argument
When the target functoin has argument with dobule pointer, the function will set an address to the argument.
So the buffer for double poitner should holds values the "parent" function will refer to.
If the data type of argument with double pointer is "int" and the name is "argumetn", the code in stub method will be as below:
<pre><code>void SampleFunction(int** argument)
{
	SampleFunction_argument[SampleFunction_called_count] = argment;
	*argument = &SampleFunction_argument_value[SampleFunction_called_count][0];

	SampleFunction_called_count++;
}
</code></pre>

### Return value
Many of functions return a value, not via pointer argument.
Stub method too.
So the buffer to store values to return.
When the function name is "SampleFunction", the name of the buffer will be "SampleFunction_return_value", and the data type of the function is "int", the code of stub will be below.
<pre><code>int SampleFunction()
{
	int return_latch = SampleFunction_return_value[SampleFunction_called_count];

	SampleFunction_called_count++;

	return return_latch;
}</code></pre>

