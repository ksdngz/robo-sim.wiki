### クラス図
```mermaid
---
title: example
---
classDiagram
  class IFunc {
    <<Interface>>
    + run(int addVal)* bool
  }
  note for IFunc "任意関数の基底クラス"
  
  class FuncHolder {
    - FUNC func
    + FuncHolder(FUNC func)
    + run(int addVal)* bool
  }

  class IFunctionFunctory {
    <<Interface>>
    + create()* ObjectFunctor 
  }

  class DummyFunctorFunctory {
    + create()* ObjectFunctor 
  }

  class DummyFunctor{
    + DummyFunctor(DummyFunctorParam param) 
    + operator()(int addVal) bool 
  }

  IFunc <|.. FuncHolder 
  IFunctionFunctory <|.. DummyFunctorFunctory 
  DummyFunctor <.. DummyFunctorFunctory : create

```

### Functorを使った実装例
Holderを使用することで、型が抽象化されている。

```cpp
using namespace std;

// Function
struct IFunc
{
	virtual bool run(int addVal) = 0;
};

template<typename FUNC>
struct FuncHolder : public IFunc
{
	FUNC func_;

	FuncHolder(FUNC func) : func_(func) {}

	bool run(int addVal) override { return func_(addVal); }
};

using ObjectFunctor = std::shared_ptr<IFunc>;
class IFunctorFactory
{
public:
	virtual ObjectFunctor create() = 0;

};

// Executor
class FunctionExecutor
{
public:
	FunctionExecutor(ObjectFunctor functor)
		: functor_(functor) {}

	void run(int addVal)
	{
		if(functor_->run(addVal))
			std::cout << "success" << std::endl;
		else
			std::cout << "failure" << std::endl;
	}

private:
	ObjectFunctor functor_;

};


// DummyFunctor
struct DummyFunctorParam
{
	int a;
};

class DummyFunctor
{
public:
	DummyFunctor(DummyFunctorParam param) 
		: param_(param) {}
	bool operator()(int addVal)
	{
		std::cout << param_.a + addVal << std::endl;
		return false;
	}
	DummyFunctorParam param_;
};

class DummyFunctorFactory : public IFunctorFactory
{
public:
	DummyFunctorFactory(DummyFunctorParam& param)
		:param_(param) {}
	virtual ObjectFunctor create() override
	{
		return std::make_shared<FuncHolder<DummyFunctor>>(param_);
	}
private:
	DummyFunctorParam& param_;

};

// Main
int main()
{
	DummyFunctorParam param;
	param.a = 2;
	std::shared_ptr<IFunctorFactory> factory = std::make_shared<DummyFunctorFactory>(param);


	ObjectFunctor functor = factory->create();
	FunctionExecutor executor(functor);
	executor.run(6);

	return 0;
}
```