```rust
use std::sync::mpsc::channel;
use std::sync::Arc;
use std::sync::atomic::{AtomicUsize, Ordering};
use std::time::Duration;
use lazy_static::lazy_static;
use threadpool::ThreadPool;

lazy_static! {
    static ref NUM: Arc<AtomicUsize> = Arc::new(AtomicUsize::new(0));
}
// or 
// static NUM: AtomicUsize = AtomicUsize::new(0);
 
fn generator_number() -> usize {
    NUM.fetch_add(1, Ordering::SeqCst)
}

fn main() {
    let pool = ThreadPool::new(10);
    let job_num = 10_usize;
    let (tx, rx) = channel();
    
    for _i in 0_usize..job_num {
        let tx = tx.clone();
        pool.execute(move||{
            let val = job();
            tx.send(val).unwrap();
        });
    }
    
    println!("---------");
    let mut ret_val = vec![];
    loop {
        let mut val = 0_usize;
        if let Ok(v) = rx.recv_timeout(Duration::from_secs(1)) { 
            val = v 
        }
        println!("{}", val);
        ret_val.push(val);

        println!("panic_count: {}", pool.panic_count());
        if ret_val.len() + pool.panic_count() >= job_num {
            break;
        }
    }
    let last_num = ret_val.iter().max().unwrap();
    
    println!("last_num: {}", last_num);
}

fn job() -> usize {
    let n = generator_number();
    // panic test
    // if n == 3 {
    //     panic!("test");
    // }
    n
}

```
## singleton
```rust
struct MyNum {
    num: AtomicUsize,
}

impl MyNum {
    fn new() -> MyNum {
        MyNum { num: AtomicUsize::new(0) }
    }

    fn generator_number(&self) -> usize {
        self.num.fetch_add(1, Ordering::SeqCst)
    }
}
lazy_static! {
    static ref NUM: MyNum = MyNum::new();
}

fn generator_number() -> usize {
    NUM.generator_number()
}
```