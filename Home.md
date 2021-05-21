Welcome to the ticonMoa wiki!

### Trouble Shooting

ViewController가 modal 형태일때 살짝 내렸다가 다시 돌아오면 viewdidAppear가 계속해서 불리는 현상이 있어서 이를 oneflag로 한번만 실행하게 구현했었음
``` swift
guard let image = selectedImage, oneflag == false else { return }
viewModel.input.executeOCR(image: image)
oneflag = true
```

이를 Rx를 도입하면서 옵져버블로 만들어주었고 한번 실행되면 컴플리트되어서 다시 구독을 하더라도 실행이 되지 않게 변경하였다
```  swift
selectedImage?
	.subscribe(onNext: { image in
			self.imageView.image = image
			self.viewModel.input.executeOCR(image: image)
	})
	.disposed(by: bag)
```



