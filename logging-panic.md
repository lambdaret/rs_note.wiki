= Logging Panic =
```
use std::panic;
use std::thread;
use core::time;
use log::{error, info, warn};

fn main(){
    log4rs::init_file("log4rs.yml", Default::default()).unwrap();
    info!("start !!!!!!");

    panic::set_hook(Box::new(|panic_info| {
        error!("{}", panic_info.to_string());
        /*
        error!("thread '<{}>' {}", thread::current().name().unwrap_or("unnamed"), panic_info.to_string());
        info!("!th_id:{:?} {:?}" , thread::current().id(), thread::current().name().unwrap_or_default());
        info!("panicInfo:{:?}" , panic_info);
        info!("payload: {:?}", panic_info.payload());
        info!("location: {:?}", panic_info.location());
        info!("message: {:?}", panic_info.to_string());
        error!("message: {:?}", panic_info.message());
        panic_info_message();
        let message = panic_info.message();

        if let Some(msg) = panic_info.payload().downcast_mut::<String>(){
            *msg = "xx".to_string();
            // let x = format!("{}", panic_info);
            // *msg = x; 
        }
        let (filename, line, column) =
            panic_info.location().map(|loc| (loc.file(), loc.line(), loc.column()))
                .unwrap_or(("<unknown>", 0, 0));
    
        let cause = panic_info.payload().downcast_ref::<String>().map(String::deref);
    
        let cause = cause.unwrap_or_else(||
            panic_info.payload().downcast_ref::<&str>().copied()
                .unwrap_or("<cause unknown>")
        );
    
        error!("panicked at '{}', {}:{}:{}", cause, filename, line, column);
         */        
    }));

    let n = 10_usize;
    
    let mut hm = vec![];
    for i in 0..n {
        let h = thread::spawn(move||{
            job1(i)
        });
        hm.push(h);
    }
    
    for (i, h) in hm.into_iter().enumerate() {

        let r = h.join();
        match r {
            Ok(ok) => {
                info!("{} {:?}", i, ok);
            },
            Err(_err) => {
                /*
                if let Some(&err_msg) = err.downcast_ref::<&str>() {
                let err_msg = match err.downcast_ref::<&'static str>() {
                    Some(&err_msg) => {
                        err_msg
                    },
                    None => match err.downcast_ref::<String>() {
                        Some(err_msg) => {
                            &err_msg[..]
                        },
                        None => "Sorry, unknown payload type",
                    }
                };
                error!("@@{} Error:{}", i, err_msg);
                */
            },
        }
    }
}

fn job1(n:usize) -> (usize, &'static str) {
    info!("{} [시작] job1 tid", n);
    let x = 3/n;  // panic
    println!("[{}]", x);
    thread::sleep(time::Duration::from_secs(2));
    info!("{} [끝]   job1", n);
    (n, "Ok")
}


```

```
refresh_rate: 1 seconds

appenders:
  # An appender named "stdout" that writes to stdout
  stdout:
    kind: console

  # An appender named "requests" that writes to a file with a custom pattern encoder
  requests:
    kind: file
    path: "log/requests.log"
    encoder:
      pattern: "{d} - {P} {I} {m}{n}"

# Set the default logging level to "warn" and attach the "stdout" appender to the root
root:
  level: debug
  appenders:
    - stdout
    - requests

loggers:
  # Raise the maximum log level for events sent to the "app::backend::db" logger to "info"
  app::backend::db:
    level: debug

  # Route log events sent to the "app::requests" logger to the "requests" appender,
  # and *not* the normal appenders installed at the root
  app::requests:
    level: debug
    appenders:
      - requests
    additive: false
```