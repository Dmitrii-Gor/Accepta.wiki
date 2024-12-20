On December 17, a question arose about the UART functionality check. At this stage, we have the following setup:

1. The host system receives a command.
1. The command is sent to the device under test.
1. The device processes the command and returns a response.
1. The host system receives the response.

This solution is simple to implement but has a blocking property caused by the timeout from **HAL_UART_RECEIVE**(we wait until the required number of bytes is received or the function exits due to a timeout).

Alternative Solution
The second option can be implemented using FreeRTOS by creating a separate task. This would allow us to create a second thread that won’t interfere with the execution of other commands.

Question
How important is it to avoid the blocking factor in the first solution?

My opinion:
I believe that switching to FreeRTOS for this task is unnecessary because:

1. The UART timeout is not very long (1-2 seconds), so it doesn’t significantly interfere with testing.
2. During scenario execution, all tests are performed autonomously, so a short timeout is not critical.
3. We won’t be able to run all testing scenarios in a single thread if a test needs to run in parallel while others are executing. For all tests, results are taken from the terminal step by step (we send a command and get a response for each).
4. Changing the logic to FreeRTOS would require reworking the testing scheme with Cucumber, which doesn’t support parallel testing by default (additional libraries would be needed). We would need to add functionality for parallel testing to split the tests into threads.