Since squire is a microkernel, all programs and drivers must communicate with messages. At the moment squire provides two ways to pass messages: simple messages and simple box messages. Full documentation can be found in libsquire/include/squire_syscall_message.h

## Simple messages
Each process has a basic queue of messages. This queue is used to pass the run parameters and can later be used for other purposes (an idea is to use this for stdin and stdout). libsquire provides two functions to encapsulate the simple message syscalls:

    /**
     * @brief Receive a message from the simple queue
     * 
     * @param buffer Pointer to buffer
     * @param length Pointer to length of buffer. Contains length of message after execution
     * @param from Pointer to variable storing from PID
     * @param flags Flags
     * @return squire_message_status_t Return status of the function
     */
    extern squire_message_status_t squire_message_simple_receive(void * buffer, size_t * length, unsigned int * from, int flags);
    
    /**
     * @brief Send a message to the simple queue
     * 
     * @param buffer Pointer to a region containing the message
     * @param length The length of the message
     * @param to The PID of the receiving process
     * @return squire_message_status_t Return status of the function
     */
    extern squire_message_status_t squire_message_simple_send(void * buffer, size_t length, unsigned int to);

The flags which can be passed to the receive function list as follow:
* 'RECEIVE_BLOCKED = 1' : the receive function is blocking and waits for a new message on the queue

## Simple box messages
Each process has a set of 256 basic message queues. libsquire provides two functions to encapsulate the simple box syscalls:

    /**
     * @brief Send a message to a simple box queue
     * 
     * @param buffer Pointer to a region containing the message
     * @param length The length of the message
     * @param to The PID of the receiving process
     * @param box The box number
     * @return squire_message_status_t Return status of the function
     */
    extern squire_message_status_t squire_message_simple_box_send(void * buffer, size_t length, unsigned int to, unsigned int box);
    
    /**
     * @brief Receive a message from a simple box queue
     * 
     * @param buffer Pointer to buffer
     * @param length Pointer to length of buffer. Contains length of message after execution
     * @param from Pointer to variable storing from PID
     * @param flags Flags
     * @param box The box number
     * @return squire_message_status_t Return status of the function
     */
    extern squire_message_status_t squire_message_simple_box_receive(void * buffer, size_t * length, unsigned int * from, int flags, unsigned int box);

The flags which can be passed to the receive function list as follow:
* 'RECEIVE_BLOCKED = 1' : the receive function is blocking and waits for a new message on the queue

## Remote procedure call
The way of message passing implies that all communication should be asynchronous. libsquire provides a synchronous way to pass messages: 'squire_rpc_box'. This function sends a message to a simple box and waits on a message on one of its own message queues. Most of the libc functions use box 255 as rpc box. 

    int squire_rpc_box(unsigned int ownbox, unsigned pid, unsigned int box, void * data, size_t length, void * buffer, size_t buffer_length);
