````Observable.defer(new Callable<ObservableSource<Integer>>() {
            public ObservableSource<Integer> call() throws Exception {
                return Observable.just(1, 2, 3).distinct();
            }
        }).subscribe(new Observer<Integer>() {
                    public void onSubscribe(Disposable disposable) {

                    }

                    public void onNext(Integer integer) {
                        System.out.println(integer);
                    }

                    public void onError(Throwable throwable) {

                    }

                    public void onComplete() {
                        System.out.println("hello rxjava2");
                    }
                });
输出结果：
* 1
* 2
* 3
* hello rxjava2