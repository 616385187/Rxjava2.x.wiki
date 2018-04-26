String [] a= {"a","a1","a2","a3","a4","a5"};
        Observable.fromArray(a).subscribe(new Observer<String>() {
            public void onSubscribe(Disposable disposable) {

            }

            public void onNext(String s) {
            System.out.println(s);
            }

            public void onError(Throwable throwable) {

            }

            public void onComplete() {

            }
        });

输出结果：
* a
* a1
* a2
* a3
* a4
* a5