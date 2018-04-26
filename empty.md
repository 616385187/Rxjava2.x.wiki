Observable.empty().subscribe(new Observer<Object>() {
            public void onSubscribe(Disposable disposable) {

            }

            public void onNext(Object o) {
                System.out.print(o.toString());
            }

            public void onError(Throwable throwable) {

            }

            public void onComplete() {
                System.out.print("hello rxjava2");
            }
        });
输出结果：
* hello rxjava2