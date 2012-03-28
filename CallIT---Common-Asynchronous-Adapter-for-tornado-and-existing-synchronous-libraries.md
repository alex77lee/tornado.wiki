I found tornado through WEB on last Sunday. After googled a lot of guilds and performance benchmarks, I appreciate it very much and love tornado.gen module especially. 

However, the lack of asynchronous libraries and the model of reinventing the wheel for its synchronous ones was very disappointing for me. So, I wrote the following util to use existing synchronous libraries or module without blocking tornado.

And I named it to CallIT which stands for “Call In Thread”. 

Samples:

	#!/usr/bin/env python
	# -*- coding: utf-8 -*-
	
	'''
	Created on Mar 25, 2012
	
	@author: Hua Hongliang 
	@email:  huahl@126.com
	'''
	
	import tornado.ioloop;
	import tornado.web;
	import tornado.httpserver;
	import tornado.websocket;
	import tornado.gen;
	from tornado.httpclient import AsyncHTTPClient;
	
	from pymongo import Connection;
	
	from callit import *;
	         
	def add(a, b):
	    print("add(a, b) is called");
	    return a + b;
	      
	def connect_mongo():
	    return Connection('localhost', 27017);
	
	def search_mongo(col):
	    res = [];
	    cur = col.find();
	    for i in cur:
	        res.append(i);
	            
	    #simulate long duration operation
	    time.sleep(5.0);
	    
	    return res;
	
	class MainHandler(tornado.web.RequestHandler):
	    
	    @tornado.web.asynchronous
	    @tornado.gen.engine
	    def get(self):
	        # exec function in thread pool
	        sum, error = yield tornado.gen.Task(CallIT().gen_exc, add, 1, 3);
	
	        # exec pymongo in thread pool
	        conn, error = yield tornado.gen.Task(CallIT().gen_exc, connect_mongo);
	        if not error:
	            json, error = yield tornado.gen.Task(CallIT().gen_exc, search_mongo, conn.test.d);
	            
	        if error:
	            self.write("org_exc: " + str(error.org_exc()));
	            self.write("<BR/><PRE color='FF'>org_traceback: " + error.org_traceback().replace("\n", "<BR/>") + "</PRE>");
	        else:
	            if json:
	                self.write(str(json));
	            else:
	                 self.write("Found on records");
	        
	        self.finish();
	        
	        if conn:
	            conn.end_request();
	        
	class EchoWebSocket(tornado.websocket.WebSocketHandler):
	    def open(self): 
	        print("WebSocket opened");
	    def on_message(self, message):
	        self.write_message(u"You said: " + message);
	    def on_close(self):
	        print("WebSocket closed");
	        
	application = tornado.web.Application([
	    (r"/websocket", EchoWebSocket),
	    (r"/", MainHandler),
	]);
	
	if __name__ == '__main__':
	    # start CallIT thread pool
	    CallIT.start_pool(5);
	    
	    application.listen(8888);    
	    tornado.ioloop.IOLoop.instance().start();
	    
	
And the source list for callit module is as below:
	
	'''
	Call In Thread using thread pool
	Created on Mar 27, 2012
	     
	@author: Hua Hongliang
	@mail:   huahl@126.com
	
	BSD license
	...
	...
	
	'''
	
	import Queue;
	import time;
	import threading;
	
	class CallITException(Exception):
	    '''
	    Raised by CallIT constructor when not started or none idle thread can be found for its running
	    or stopped. RUN_ERROR exception is raised when executing the called if failed
	    '''
	    NOT_STARTED = 1;
	    TOO_BUSY    = 2;
	    STOPPED     = 3;
	    RUN_ERROR   = 4;
	    
	    def __init__(self, errcode, org_exc = None, org_traceback = None):
	        '''
	        NOT_STARTED, TOO_BUSY or STOPPED
	        '''
	        self.__error_code = errcode;
	        
	        self.__org_exc = org_exc;
	        self.__org_traceback = org_traceback;
	        
	    def error_code(self):
	        
	        return self.__error_code;
	    
	    def org_exc(self):
	        return self.__org_exc;
	    
	    def org_traceback(self):
	        return self.__org_traceback;
	    
	class CallIT(object):
	    '''
	    Call functions or method using thread pool.
	    '''
	    
	    # thread pool
	    __pool_pending_calls = None;
	    __pool_size = 0;
	    __pool_thread_ids = None;
	    __quit = False;
	    
	    @classmethod
	    def has_pendings(cls):
	        '''
	        True if pending calls exist
	        '''
	        return cls.__pool_pending_calls != None and not cls.__pool_pending_calls.empty();
	    
	    @classmethod
	    def start_pool(cls, poolsize):
	        '''
	        start thread pool and prepare to handle calling requests.
	        poolsize specifies how many threads should be used to run calling requests 
	        and should be greater or equal 1. Note that the poolsize is also specifies
	        the size of backlog for requests.  
	        '''
	        if cls.__pool_pending_calls != None:
	            # started already
	            return;
	        
	        cls.__quit = False;
	        cls.__pool_size = poolsize;
	        
	        cls.__pool_pending_calls = Queue.Queue(cls.__pool_size);
	        cls.__pool_thread_ids = Queue.Queue(cls.__pool_size);
	        
	        ndx = 0;
	        while ndx < cls.__pool_size:
	            #thread.start_new_thread(cls.__worker_thread, (ndx,));
	            t = threading.Thread(None, cls.__worker_thread, "CallIT-" + str(ndx), (ndx, ));
	            t.start();
	            ndx += 1;
	               
	    @classmethod
	    def stop_pool(cls):
	        if not cls.__pool_pending_calls:
	            return;
	        
	        cls.__quit = True;
	        
	        ndx = 0;
	        while ndx < cls.__pool_size:
	            CallIT().exc(None, cls.__dummy_stopping_call);
	            ndx += 1;
	        
	        while not cls.__pool_thread_ids.empty():
	            time.sleep(0.05);
	            
	        while not cls.__pool_pending_calls.empty():    
	            cls.__pool_pending_calls.get(block = False);
	            
	        cls.__pool_thread_ids = None;
	        cls.__pool_pending_calls = None;
	
	    def __init__(self):
	        self.callee_callback = None;
	        self.callee = None;
	        self.args = None;
	        self.kwargs = None;
	        self.gen_callback = None;
	        
	        self.response = None;
	        self.error = None;
	        
	    def __cleanup(self):
	        self.callee_callback = None;
	        self.callee = None;
	        self.args = None;
	        self.kwargs = None;
	        self.gen_callback = None;
	        
	        self.response = None;
	        self.error = None;
	        
	    def gen_exc(self, callee, *args, **kwargs):
	        '''
	        Should be only used with tornado.gen
	        
	        Using tornado.gen.Task to yield a async call to fucntion callee with args and kwargs.
	        The Task will return a tuple of (response, error), where error is a
	        CallITException instance if failed.
	        
	        sample:
	            response, error = yield tornado.gen.Task(CallIT().gen_exc, someFunc, arg1, arg2, ... );        
	            if error:
	                print("org_exc: " + str(error.org_exc()));
	                print("org_traceback: " + error.org_traceback());
	            else:
	                handle(response);
	
	        '''        
	        
	        self.gen_callback = kwargs["callback"];
	        del kwargs["callback"];
	        
	        self.exc(self.__gen_exc_callback, callee, *args, **kwargs);
	        
	    def exc(self, callee_callback, callee, *args, **kwargs):
	        '''
	        Can be used directly without tornado.gen
	        
	        Call a callee function with arguments in thread pool and call the callee_callback(if not None) with the CallIT object, 
	        response and error when finished. CallITException is raised immediately if none idle thread was found.  
	        
	        The class method start_pool(poolsize) should be called before any CallIT object is constructed.
	        '''
	        if CallIT.__quit and callee != CallIT.__dummy_stopping_call:
	            raise CallITException(CallITException.STOPPED);
	        if not CallIT.__pool_pending_calls:
	            raise CallITException(CallITException.NOT_STARTED);
	            
	        self.callee_callback = callee_callback;
	        self.callee = callee;
	        self.args = args;
	        self.kwargs = kwargs;
	        
	        # add to pool
	        try:
	            CallIT.__pool_pending_calls.put(self);
	        except Queue.Full:
	            raise CallITException(CallITException.TOO_BUSY);
	        
	    def __exc(self):
	        '''
	        Pick up an idle thread and run self.callee in the thread, 
	        if failed to found a idle thread, TooBusyException is raised.
	        '''
	        res = None;
	        err = None;
	        try:
	            res = self.callee(*self.args, **self.kwargs);
	        except Exception as inst:
	            import traceback
	            tb = traceback.format_exc();
	            print(tb);
	            err = CallITException(CallITException.RUN_ERROR, inst, tb);
	        
	        if self.callee_callback:
	            self.callee_callback(res, err);
	        
	    def __gen_exc_callback(self, response, error):
	        from tornado.ioloop import IOLoop;
	        
	        if error:
	            print "gen_callback error: ", error;
	            self.error = error;
	        else:    
	            print "gen_callback response: ", response;
	            self.response = response;
	          
	        # should return to IOLoop thread  
	        IOLoop.instance().add_callback(self.__io_callback);
	        
	    def __io_callback(self):            
	        self.gen_callback((self.response, self.error));
	        self.__cleanup();
	        
	        
	    @classmethod
	    def __dummy_stopping_call():
	        '''
	        dummy task used to stop thread pooling immediately. 
	        '''
	        pass;
	                
	    @classmethod
	    def __worker_thread(cls, id):
	        print("CallIT worker[%d] started" % id);
	        cls.__pool_thread_ids.put(id);
	        while not cls.__quit:
	            callit = cls.__pool_pending_calls.get(block = True);
	            callit.__exc();
	                
	        
	        print("CallIT worker[%d] stopped" % id);
	        cls.__pool_thread_ids.get(block = True);
	        
	        
	### test        
	if __name__ == "__main__":
	            
	    def add(a, b = 0):
	        return a + b;
	    
	    class TestObject(object):
	        def __init__(self, base = 0):
	            self._base = base;
	            
	        def add(self, addent):
	            self._base += addent;
	            return self._base;
	            
	        def test_kwargs(self, **kwargs):
	            return kwargs["email"];
	        
	        def test_except(self):
	            raise Exception("TestException");
	            
	            
	    def callit_handler(response, error):
	        if error:
	            print("callit_handler error:\n" + str(error) + "\n");
	            return;
	        
	        print("callit_handler finished with no error, response: " + str(response) + "\n");
	        
	    # init CallIT thread pool
	    CallIT.start_pool(5);
	    
	    print("CallIT().exc(add, 1, 3).exc(): ");
	    try: CallIT().exc(callit_handler, add, 1, b = 3);
	    except CallITException as e: print("CallITException %d" % e.error_code())
	    
	    print("CallIT().exc(TestObject(5).add, 1): ");
	    try: CallIT().exc(callit_handler, TestObject(5).add, 1);
	    except CallITException as e: print("CallITException %d" % e.error_code())
	    
	    print("CallIT().exc(TestObject().test_kwargs): ");
	    try: CallIT().exc(callit_handler, TestObject().test_kwargs, **{"email": "huahl@126.com", "name": "huahl"});
	    except CallITException as e: print("CallITException %d" % e.error_code())
	    
	    print("CallIT().exc(TestObject().test_except): ");
	    try: CallIT().exc(callit_handler, TestObject().test_except);
	    except CallITException as e: print("CallITException %d" % e.error_code())
	
	    while CallIT.has_pendings():
	          time.sleep(0.05);
	    
	    CallIT.stop_pool();
	    
	    while CallIT.has_pendings():
	          time.sleep(0.05);
	    
	    print("Application quit!")