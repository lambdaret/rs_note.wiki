```rust
use std::sync::mpsc::channel;
use std::sync::Arc;
use std::sync::atomic::{AtomicUsize, Ordering};
use lazy_static::lazy_static;
use threadpool::ThreadPool;

lazy_static! {
    static ref NUM: Arc<AtomicUsize> = Arc::new(AtomicUsize::new(0));
}
 
fn generator_number() -> usize {
    NUM.fetch_add(1, Ordering::SeqCst)
}

fn main() {
    let pool = ThreadPool::new(10);
    let job_num = 10000000_usize;
    let (tx, rx) = channel();
    
    for _i in 0_usize..job_num {
        let tx = tx.clone();
        pool.execute(move||{
            let val = job();
            tx.send(val).unwrap();
        });
    }
    
    println!("---------");
    let last_num = rx.iter().take(job_num).max().unwrap();
    println!("last_num: {}", last_num);
}

fn job() -> usize {
    generator_number()
}

```