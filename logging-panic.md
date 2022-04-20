# Logging Panic 
```rust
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
## log4rs.yml 
```yaml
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
## requests.log
```
2022-04-20T07:17:30.429657300+00:00 - 31318 140579989386432 start !!!!!!
2022-04-20T07:17:30.430526300+00:00 - 31318 140579987277568 0 [시작] job1 tid
2022-04-20T07:17:30.430932500+00:00 - 31318 140579916740352 1 [시작] job1 tid
2022-04-20T07:17:30.431240400+00:00 - 31318 140579914639104 2 [시작] job1 tid
2022-04-20T07:17:30.431632700+00:00 - 31318 140579912537856 3 [시작] job1 tid
2022-04-20T07:17:30.431981300+00:00 - 31318 140579899930368 9 [시작] job1 tid
2022-04-20T07:17:30.432342300+00:00 - 31318 140579908335360 5 [시작] job1 tid
2022-04-20T07:17:30.432848500+00:00 - 31318 140579906234112 6 [시작] job1 tid
2022-04-20T07:17:30.433264+00:00 - 31318 140579904132864 7 [시작] job1 tid
2022-04-20T07:17:30.433732700+00:00 - 31318 140579902031616 8 [시작] job1 tid
2022-04-20T07:17:30.434216700+00:00 - 31318 140579910436608 4 [시작] job1 tid
2022-04-20T07:17:30.434724500+00:00 - 31318 140579987277568 panicked at 'attempt to divide by zero', src/main.rs:88:13
2022-04-20T07:17:32.431945200+00:00 - 31318 140579916740352 1 [끝]   job1
2022-04-20T07:17:32.432411200+00:00 - 31318 140579914639104 2 [끝]   job1
2022-04-20T07:17:32.432737500+00:00 - 31318 140579912537856 3 [끝]   job1
2022-04-20T07:17:32.433096300+00:00 - 31318 140579899930368 9 [끝]   job1
2022-04-20T07:17:32.433505300+00:00 - 31318 140579906234112 6 [끝]   job1
2022-04-20T07:17:32.433844600+00:00 - 31318 140579908335360 5 [끝]   job1
2022-04-20T07:17:32.434341900+00:00 - 31318 140579904132864 7 [끝]   job1
2022-04-20T07:17:32.434948600+00:00 - 31318 140579902031616 8 [끝]   job1
2022-04-20T07:17:32.435263800+00:00 - 31318 140579910436608 4 [끝]   job1
2022-04-20T07:20:14.849071500+00:00 - 32256 140538930672832 start !!!!!!
2022-04-20T07:20:14.849782800+00:00 - 32256 140538928563968 0 [시작] job1 tid
2022-04-20T07:20:14.850047300+00:00 - 32256 140538924361472 2 [시작] job1 tid
2022-04-20T07:20:14.850388900+00:00 - 32256 140538926462720 1 [시작] job1 tid
2022-04-20T07:20:14.851889300+00:00 - 32256 140538922247936 3 [시작] job1 tid
2022-04-20T07:20:14.852754+00:00 - 32256 140538920134400 4 [시작] job1 tid
2022-04-20T07:20:14.853419900+00:00 - 32256 140538309244672 8 [시작] job1 tid
2022-04-20T07:20:14.853963500+00:00 - 32256 140538928563968 panicked at 'attempt to divide by zero', src/main.rs:83:13
2022-04-20T07:20:14.854635300+00:00 - 32256 140538915907328 6 [시작] job1 tid
2022-04-20T07:20:14.855303500+00:00 - 32256 140538441361152 9 [시작] job1 tid
2022-04-20T07:20:14.855920900+00:00 - 32256 140538443462400 7 [시작] job1 tid
2022-04-20T07:20:14.856496500+00:00 - 32256 140538918020864 5 [시작] job1 tid
2022-04-20T07:20:16.851349700+00:00 - 32256 140538924361472 2 [끝]   job1
2022-04-20T07:20:16.852174200+00:00 - 32256 140538926462720 1 [끝]   job1
2022-04-20T07:20:16.852659500+00:00 - 32256 140538930672832 1 (1, "Ok")
2022-04-20T07:20:16.853138200+00:00 - 32256 140538922247936 3 [끝]   job1
2022-04-20T07:20:16.853557900+00:00 - 32256 140538930672832 2 (2, "Ok")
2022-04-20T07:20:16.854050700+00:00 - 32256 140538920134400 4 [끝]   job1
2022-04-20T07:20:16.854612600+00:00 - 32256 140538930672832 3 (3, "Ok")
2022-04-20T07:20:16.855019100+00:00 - 32256 140538309244672 8 [끝]   job1
2022-04-20T07:20:16.855488+00:00 - 32256 140538930672832 4 (4, "Ok")
2022-04-20T07:20:16.855969200+00:00 - 32256 140538915907328 6 [끝]   job1
2022-04-20T07:20:16.856511600+00:00 - 32256 140538441361152 9 [끝]   job1
2022-04-20T07:20:16.856892100+00:00 - 32256 140538443462400 7 [끝]   job1
2022-04-20T07:20:16.857519400+00:00 - 32256 140538918020864 5 [끝]   job1
2022-04-20T07:20:16.858235500+00:00 - 32256 140538930672832 5 (5, "Ok")
2022-04-20T07:20:16.858861400+00:00 - 32256 140538930672832 6 (6, "Ok")
2022-04-20T07:20:16.859468800+00:00 - 32256 140538930672832 7 (7, "Ok")
2022-04-20T07:20:16.860051200+00:00 - 32256 140538930672832 8 (8, "Ok")
2022-04-20T07:20:16.860662400+00:00 - 32256 140538930672832 9 (9, "Ok")

```