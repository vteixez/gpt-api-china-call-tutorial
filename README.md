# GPT API国内调用教程：从环境准备到第一个可用请求

拿到密钥之后，很多人的第一反应是复制一段网上的示例代码，运行，然后得到一个 401 或者超时。

问题通常不在代码本身，而在**密钥怎么放、地址怎么填、报错怎么读**这三件事上。

这篇 **GPT API国内调用教程**按实际操作顺序展开：先准备什么，代码怎么写，报错怎么排查，最后是让调用长期稳定的几个习惯。

如果你还没有可用的接口来源，可以先查看下面的平台文档，确认基础地址与可用模型：

> AI API 中转站：<https://quanzil.com>
>
> AI API 中转站：<https://quanzil.net>

文中的密钥和地址均为占位写法，实际值以你所使用平台或官方控制台为准。

## 一、开始之前需要准备什么

先把三样东西凑齐，缺一样都会卡住。

| 准备项 | 说明 |
| --- | --- |
| API Key | 调用凭证，从控制台或平台后台获取 |
| 基础地址 | 接口的 base_url，可能是官方地址，也可能是中转地址 |
| 运行环境 | Python 3.8 及以上，能联网的终端 |

关于基础地址要特别说明：**它决定请求发到哪里**。

- 使用官方接口：通常不需要手动设置，SDK 默认就是官方地址。
- 使用中转接口：必须显式传入 `base_url`，否则请求仍会发到官方地址，然后因为密钥不匹配而失败。

这是国内调用时最常见的第一个错误。

## 二、安装 SDK

推荐使用官方 Python SDK，它对各种兼容接口的支持最好。

```bash
pip install openai
```

如果环境里已安装，建议升级到较新的版本，旧版本可能缺少对新参数的支持。

```bash
pip install --upgrade openai
```

确认版本：

```bash
python -c "import openai; print(openai.__version__)"
```

## 三、把密钥放进环境变量

不要写死在代码里。密钥一旦进入代码，就可能随提交、截图或日志泄露。

### macOS / Linux

```bash
export OPENAI_API_KEY="你的密钥"
export OPENAI_BASE_URL="你的基础地址"
```

想让配置长期生效，把这两行加到 shell 配置文件（如 `~/.zshrc` 或 `~/.bashrc`），然后重新加载。

### Windows PowerShell

```powershell
$env:OPENAI_API_KEY = "你的密钥"
$env:OPENAI_BASE_URL = "你的基础地址"
```

如需长期生效，在"系统环境变量"中添加，配置后需要重新打开终端。

### 验证是否生效

```bash
# macOS / Linux
echo $OPENAI_API_KEY
```

```powershell
# Windows
echo $env:OPENAI_API_KEY
```

输出为空就说明当前窗口没有读到，先解决这一步再往下走。

## 四、发出第一个请求

下面这段代码可以直接运行，只需把模型标识换成你实际可用的。

```python
import os
from openai import OpenAI

client = OpenAI(
    api_key=os.environ["OPENAI_API_KEY"],
    base_url=os.environ.get("OPENAI_BASE_URL"),
)

response = client.chat.completions.create(
    model="你的模型标识",
    messages=[
        {"role": "system", "content": "你是一个简洁的助手。"},
        {"role": "user", "content": "用一句话说明什么是 API。"}
    ],
)

print(response.choices[0].message.content)
```

运行后能打印出一句话，就说明链路通了。

### 如果使用的是兼容接口

部分服务商更倾向使用响应式接口，但在国内最常见、兼容性最好的仍是 `client.chat.completions.create` 这种形式。如果你的平台文档给出了不同的调用示例，以平台文档为准。

### 关于模型标识

模型标识必须准确。平台页面上写的"GPT 系列""最新版"这类展示名称不能直接填进代码。

通常需要查看文档中的模型列表，复制完整的 ID，例如 `gpt-4o`、`gpt-4o-mini` 这类形式。

## 五、处理返回值的正确方式

新手容易直接取 `message.content`，但在真实项目里建议处理几种情况。

```python
if response.choices:
    content = response.choices[0].message.content
    if content:
        print(content)
    else:
        print("模型未返回文本内容")
else:
    print("没有候选结果")
```

同时建议打印用量信息，便于估算成本：

```python
usage = response.usage
print(usage.prompt_tokens, usage.completion_tokens, usage.total_tokens)
```

这三项分别是输入、输出和总用量。国内调用时如果发现费用增长快，问题多半出在输入侧。

## 六、流式输出：改善长回答体验

当回答较长时，一次性等待可能造成明显延迟。开启流式可以边生成边显示。

```python
stream = client.chat.completions.create(
    model="你的模型标识",
    messages=[{"role": "user", "content": "介绍一下 REST 和 GraphQL 的区别"}],
    stream=True,
)

for chunk in stream:
    if chunk.choices and chunk.choices[0].delta.content:
        print(chunk.choices[0].delta.content, end="")
```

注意这里要判断 `delta.content` 是否存在。思考型或分段返回的响应里，某些 chunk 的内容字段可能是空的或结构不同，直接取值会报错。

## 七、报错怎么排查

这是国内调用教程里最实用的一节。看到报错先看**状态码**，而不是猜。

### 401：鉴权失败

依次检查：

1. 环境变量是否真的读到了，`echo` 一次。
2. 密钥是否完整，有没有多出空格或换行。
3. 密钥和 `base_url` 是否属于同一来源。用 A 平台的密钥去调 B 平台地址是典型错误。
4. 密钥是否过期或额度耗尽。

### 404：地址或路径不对

重点检查 `base_url`。

常见错误是把完整路径写进去，例如填成 `https://xxx.com/v1/chat/completions`。SDK 会在这个基础上再拼路径，结果就是 404。

正确做法是只填到域名或到 `/v1` 为止，以平台文档说明为准。

### 429：频率限制或额度问题

可能触发限流，也可能是账户余额不足。

处理方式：降低并发、增加重试间隔；同时确认账单状态。

### 400：参数错误

常见原因：

- 模型标识写错。
- 传了该模型不支持的参数。
- 消息格式不符合要求。

建议先做最小化测试：只保留 `model` 和一条 `messages`，看是否能通，再逐步加参数。

### 超时或连接失败

这一类多半与网络有关。可以这样排查：

1. 用 `curl` 直接访问一次接口地址，确认网络能够到达。
2. 测试单次短请求是否失败，排除上下文过长的影响。
3. 如果是代理环境，确认代理设置是否被 Python 继承。

```bash
curl -X POST "你的完整接口地址" \
  -H "Authorization: Bearer 你的密钥" \
  -H "Content-Type: application/json" \
  -d '{"model":"你的模型标识","messages":[{"role":"user","content":"hello"}]}'
```

用 `curl` 测通而 Python 不通，问题就在本地依赖或环境变量；两边都不通，问题在地址或网络。

## 八、国内调用时的稳定性建议

### 设置超时与重试

默认超时可能很长，遇到无响应会卡住整个程序。

```python
from openai import OpenAI

client = OpenAI(
    api_key=os.environ["OPENAI_API_KEY"],
    base_url=os.environ.get("OPENAI_BASE_URL"),
    timeout=60.0,
    max_retries=2,
)
```

合理设置重试次数。重试过多在网络波动时会放大费用。

### 控制上下文长度

不要把整份文档直接塞进请求。上下文越长，输入成本越高，响应也越慢。

可行的做法：

- 只发送相关片段。
- 对历史对话做摘要，只保留必要轮次。
- 给系统提示加上"回答尽量简洁"的约束。

### 加一层简单的重试逻辑

对可重试的错误做有限次重试，对参数错误则直接抛出，避免无效消耗。

```python
for attempt in range(3):
    try:
        response = client.chat.completions.create(
            model="你的模型标识",
            messages=[{"role": "user", "content": "hello"}],
        )
        break
    except Exception as e:
        if attempt == 2:
            raise
        time.sleep(2 ** attempt)
```

### 关注用量而不是单价

国内调用时容易只比较单价，但账单由输入和输出共同决定。定期查看 `usage` 字段和后台用量记录，比研究单价更有价值。

## 九、能不能不写代码验证

可以，用 `curl` 就够。它排除了 SDK 版本、环境变量等干扰，只看接口本身。

```bash
curl -X POST "你的完整接口地址" \
  -H "Authorization: Bearer 你的密钥" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "你的模型标识",
    "messages": [{"role": "user", "content": "只回复 OK"}]
  }'
```

如果返回 `OK`，说明接口可用，接下来只需让代码正确读到密钥和地址。

这个顺序很重要：**先用最小依赖验证接口，再排查代码**。

## 十、几个常见误解

**以为密钥叫 OPENAI_API_KEY 就一定走官方。** 密钥名称只是变量名，请求发到哪里由 `base_url` 决定。

**以为能聊天就够了。** 如果需要结构化输出、工具调用或批量处理，要额外测试这些功能是否被支持。普通对话正常，不代表复杂功能也能用。

**以为换了接口要改很多代码。** 只要接口兼容，通常只需要改 `base_url` 和密钥两处，其余代码可以保持不动。这也是选择兼容接口的主要原因。

**以为密钥能共享。** 多人共用一个密钥会带来用量无法区分、容易触发限流等问题，建议按环境分别申请。

## 常见问题

### 国内调用必须先出国网络吗？

取决于你使用的接口地址。使用中转地址通常可以直接访问；使用官方地址则需要自行处理网络可达性。具体以你实际使用的接口为准。

### 调用返回空内容怎么办？

检查响应结构。部分模型的输出字段位置不同，或者被截断。建议打印完整响应体，确认字段名。

### Python 读取环境变量为空？

在 IDE 中运行时，IDE 可能没有继承终端的变量。可以先在终端导出后，从终端启动程序；或在 IDE 的运行配置里单独设置。

### 需要装代理工具吗？

如果是中转接口，一般情况下不需要；如果是官方接口，视网络情况而定。可以先 `curl` 测一次，再决定。

### 密钥多久轮换一次？

没有统一标准。建议在开发、测试、生产环境使用不同密钥，一旦怀疑泄露立即作废重建。

### 并发高的时候怎么办？

先确认平台或官方的速率限制，在客户端做队列控制和退避重试，不要无限并发。

## 小结

把 GPT API 在国内跑通，实际步骤并不复杂：

1. 准备密钥和基础地址，确认二者属于同一来源。
2. 安装官方 SDK，把配置放进环境变量。
3. 用最小参数发一次请求，看到返回即说明链路正常。
4. 报错时先看状态码：401 查鉴权，404 查地址，429 查限流，400 查参数。
5. 加上超时、重试和上下文控制，才适合长期运行。

如果你希望先以较低的接入成本完成一次验证，可以从查看平台文档和一个最小请求开始：

> AI API 中转站：<https://quanzil.com>
>
> AI API 中转站：<https://quanzil.net>
