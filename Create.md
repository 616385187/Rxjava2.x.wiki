    ``Observable.create(new ObservableOnSubscribe<String>() {
            public void subscribe(ObservableEmitter<String> observableEmitter) {
                for (int i =0;i<3;i++){
                    observableEmitter.onNext(i+"");
                }
                observableEmitter.onComplete();
            }
        }).subscribe(new Observer<String>() {
            public void onSubscribe(Disposable disposable) {

            }

            public void onNext(String s) {
                System.out.println(s);
            }

            public void onError(Throwable throwable) {

            }

            public void onComplete() {
                System.out.println("hello rxjava2");
            }
        });
输出结果：
* 0
* 1
* 2
* hello rxjava2