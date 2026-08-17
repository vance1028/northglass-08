# Bug Reproduction

## 包的性质

当前 test_model_fix 保存的是被测模型修复后的结果源码，不是初始含 Bug 源码。要复现原始缺陷，必须检出下面固定的 parent SHA；不要在当前修复结果源码上期待重新出现修复前失败。生成系统使用的可信验证补丁和完整验证日志仅在本地留存，不提交到结果分支。

## 问题现象

通过 HTTP 申领超过库存数量的物资时，响应正文说明库存不足，但状态码是 400；接口约定库存冲突应返回 409。请调查状态码为何降级，给出准确根因和实际证据，先不要改代码。

## 含 Bug 版本

- 仓库：vance1028/northglass-08
- 仓库地址：https://github.com/vance1028/northglass-08.git
- parent SHA：de799b181d49daa172dc5183fa835290e93b0907

## 复现步骤

```bash
git clone -- https://github.com/vance1028/northglass-08.git bug-repro
cd bug-repro
git checkout --detach de799b181d49daa172dc5183fa835290e93b0907
go test ./internal/httpapi -run TestHandler_MaterialFlow -count=1 -v
```

## 双架构完整错误信息

### linux/amd64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/httpapi -run TestHandler_MaterialFlow -count=1 -v
=== RUN   TestHandler_MaterialFlow
    handler_test.go:245: over-requisition should return 409, got 400
--- FAIL: TestHandler_MaterialFlow (0.00s)
FAIL
FAIL	patrolstation/internal/httpapi	0.003s
FAIL

```

stderr：

```text
warning: internal/httpapi/handler_test.go has type 100755, expected 100644
warning: internal/httpapi/handler_test.go has type 100755, expected 100644

```

### linux/arm64

- 容器内复现预期退出码：1
- 容器内复现实际退出码：1

stdout：

```text
$ go test ./internal/httpapi -run TestHandler_MaterialFlow -count=1 -v
=== RUN   TestHandler_MaterialFlow
    handler_test.go:245: over-requisition should return 409, got 400
--- FAIL: TestHandler_MaterialFlow (0.07s)
FAIL
FAIL	patrolstation/internal/httpapi	0.343s
FAIL

```

stderr：

```text
warning: internal/httpapi/handler_test.go has type 100755, expected 100644
warning: internal/httpapi/handler_test.go has type 100755, expected 100644

```

## 通过条件

准确定位库存不足被映射为 400 的 Go 文件、具体符号和完整错误传播机制，并用实际 HTTP 定向复现支撑；调查结束时目标仓库保持零改动。
