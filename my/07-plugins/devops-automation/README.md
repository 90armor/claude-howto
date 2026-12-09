<!-- i18n-source: 07-plugins/devops-automation/README.md -->
<!-- i18n-source-sha: 64a30cd -->
<!-- i18n-date: 2026-12-09 -->

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../../../resources/logos/claude-howto-logo-dark.svg">
  <img alt="Claude How To" src="../../../resources/logos/claude-howto-logo.svg">
</picture>

# DevOps Automation Plugin

Deploy လုပ်ခြင်း၊ monitoring နဲ့ incident ကိုင်တွယ်ခြင်းအတွက် ပြည့်စုံတဲ့ DevOps automation ပါ။

<a id="features"></a>

## Feature တွေ

✅ အလိုအလျောက် deploy လုပ်ခြင်း
✅ Rollback လုပ်ငန်းစဉ်တွေ
✅ System health ကို စောင့်ကြည့်ခြင်း
✅ Incident ကိုင်တွယ်တဲ့ workflow တွေ
✅ Kubernetes integration

<a id="installation"></a>

## Install လုပ်ခြင်း

```bash
claude --plugin-dir ./07-plugins/devops-automation
```

Load မလုပ်ခင် plugin ကို စစ်ပါ:

```bash
claude plugin validate ./07-plugins/devops-automation
```

<a id="whats-included"></a>

## ပါဝင်တာတွေ

<a id="slash-commands"></a>

### Slash Command တွေ

Plugin command တွေကို `plugin.json` ထဲက plugin `name` နဲ့ namespace ခွဲထားပါတယ်:

- `/devops-automation:deploy` - Production ဒါမှမဟုတ် staging ကို deploy လုပ်ပါတယ်
- `/devops-automation:rollback` - အရင် version ကို rollback လုပ်ပါတယ်
- `/devops-automation:status` - System health ကို စစ်ပါတယ်
- `/devops-automation:incident` - Production incident တွေကို ကိုင်တွယ်ပါတယ်

<a id="subagents"></a>

### Subagent တွေ
- `deployment-specialist` - Deploy လုပ်ငန်းတွေ
- `incident-commander` - Incident ညှိနှိုင်းခြင်း
- `alert-analyzer` - System health ခွဲခြမ်းစိတ်ဖြာခြင်း

<a id="scripts"></a>

### Script တွေ
- `deploy.sh` - Deploy automation
- `rollback.sh` - Rollback automation
- `health-check.sh` - Health check utility တွေ

<a id="hooks"></a>

### Hook တွေ

`hooks/hooks.json` က script နှစ်ခုလုံးကို Bash tool call တွေပေါ်မှာ register လုပ်ထားပါတယ်။ Script တွေက deploy command တွေ (`deploy.sh`၊ `rollback.sh`၊ `kubectl apply`၊ `kubectl set image`၊ `kubectl rollout restart|undo`၊ `helm install|upgrade|rollback`) ပေါ်မှာပဲ အလုပ်လုပ်ပြီး တခြား command တိုင်းအတွက် 0 နဲ့ exit ဖြစ်ပါတယ်:

- `pre-deploy.js` (`PreToolUse`): `kubectl` မရှိရင် ဒါမှမဟုတ် cluster ကို မရောက်နိုင်ရင် command ကို block လုပ်ပြီး (exit code 2) Claude က အကြောင်းရင်းကို မြင်ရပါတယ်
- `post-deploy.js` (`PostToolUse`): Deploy ကို စစ်ပြီး မအောင်မြင်ရင် Claude ကို ပြောပါတယ်။ `DEPLOY_DEPLOYMENT` ကို set လုပ်ထားရင် pod အသစ်တွေကို စောင့်ပေးတဲ့ `kubectl rollout status` (120s အထိ) ကို run ပါတယ်။ မဟုတ်ရင် `DEPLOY_APP_LABEL` ကို set လုပ်ထားရင် အဲဒီ label ပါတဲ့ pod တွေ Ready ဖြစ်တဲ့အထိ `kubectl wait` နဲ့ စောင့်တဲ့ fallback ကို သုံးပါတယ်။ Ready ဖြစ်နေဆဲ pod အဟောင်းတွေလည်း ဒီစစ်ဆေးမှုကို pass ဖြစ်ပါတယ်။ နှစ်ခုလုံး set မလုပ်ထားရင် စစ်ဆေးမှုကို ကျော်ပါတယ်။ Claude ဆီ ပို့တဲ့ မှတ်ချက်ထဲမှာ ဘယ်စစ်ဆေးမှုကို run ခဲ့လဲ ဖော်ပြပါတယ်

Hook နှစ်ခုလုံးက cluster state ကိုပဲ ဖတ်ပါတယ် (`kubectl version`၊ `cluster-info`၊ `rollout status`၊ `wait`)။

Command ကို ဘယ်လို မှတ်မိသလဲ: Script တွေက heredoc body နဲ့ quote ထဲက string တွေကို ဖယ်ထုတ်ပြီး command ကို newline၊ `&&`၊ `||`၊ `;`၊ `|` နဲ့ `&` တွေမှာ ခွဲပါတယ်။ ပြီးရင် အပိုင်းတစ်ခုချင်းစီရဲ့ ပထမဆုံး စကားလုံးကို ကြည့်ပါတယ် (`VAR=value`၊ `sudo` ဒါမှမဟုတ် `env` လို wrapper တွေ၊ `do`၊ `then` ဒါမှမဟုတ် `!` လို shell keyword တွေရဲ့ နောက်က စကားလုံးကို ကြည့်ပါတယ်)။ Verb ရှေ့က global flag တွေကိုလည်း ထည့်တွက်လို့ `kubectl -n prod apply` နဲ့ `helm -n prod upgrade` က deploy ဖြစ်ပြီး `echo "kubectl apply"`၊ `cat scripts/deploy.sh` နဲ့ `git commit -m "helm upgrade notes"` ကတော့ deploy မဟုတ်ပါဘူး။ ဒါက shell parser မဟုတ်ဘဲ heuristic တစ်ခုပဲ ဖြစ်ပါတယ်: Quote ထဲမှာ ဝှက်ထားတဲ့ deploy (`bash -c "kubectl apply …"`)၊ တခြား wrapper (`ssh`၊ `xargs`၊ `make deploy`) ဒါမှမဟုတ် wrapper flag (`sudo -E`၊ `env -i`) နောက်ကွယ်က deploy၊ `source` ဒါမှမဟုတ် `.` နဲ့ run တဲ့ deploy၊ quote ထဲက script path (`"./scripts/deploy.sh"`) ကနေ စတဲ့ deploy၊ မကိုက်ညီတဲ့ quote ဒါမှမဟုတ် `<<<` here-string နောက်မှာ ထားတဲ့ deploy၊ တခြား script တွေထဲက deploy တွေကို လွတ်သွားနိုင်ပါတယ်။ `kubectl -n apply get pods` လို ထူးဆန်းတဲ့ flag value တွေမှာလည်း မှားပြီး trigger ဖြစ်နိုင်ပါတယ်။ Safety boundary အဖြစ် အားမကိုးပါနဲ့။

Deploy command run နေတုန်း `Ctrl+Enter` ကို နှိပ်လိုက်လို့ turn ပြီးသွားရင် command ပြီးတဲ့အခါ post-deploy hook က run ပါသေးတယ်။ ဒါပေမဲ့ Claude Code က hook ရဲ့ `timeout` ဘယ်လောက်ပဲ ဖြစ်ဖြစ် 10 စက္ကန့်အကြာမှာ kill လုပ်လိုက်လို့ စစ်ဆေးမှု မပြီးနိုင်ပါဘူး။

<a id="usage"></a>

## အသုံးပြုပုံ

<a id="deploy-to-staging"></a>

### Staging ကို Deploy လုပ်ခြင်း
```text
/devops-automation:deploy staging
```

<a id="deploy-to-production"></a>

### Production ကို Deploy လုပ်ခြင်း
```text
/devops-automation:deploy production
```

### Rollback
```text
/devops-automation:rollback production
```

<a id="check-status"></a>

### Status စစ်ခြင်း
```text
/devops-automation:status
```

<a id="handle-incident"></a>

### Incident ကိုင်တွယ်ခြင်း
```text
/devops-automation:incident
```

<a id="requirements"></a>

## လိုအပ်ချက်တွေ

- Claude Code 2.1+
- Node.js (hook script တွေကို run ပါတယ်)
- Kubernetes CLI (kubectl)
- Cluster access ကို configure လုပ်ထားခြင်း

## Configuration

Hook တွေနဲ့ script တွေက ပုံမှန် `kubectl` configuration (`~/.kube/config`၊ ဒါမှမဟုတ် set လုပ်ထားရင် `KUBECONFIG`) ကို သုံးပါတယ်။

Post-deploy စစ်ဆေးမှုအတွက် (မထည့်လည်း ရပါတယ်။ `DEPLOY_DEPLOYMENT` ကို set လုပ်ပါ၊ pod-ready fallback အတွက်ဆိုရင် `DEPLOY_APP_LABEL` ကို set လုပ်ပါ):
```bash
export DEPLOY_DEPLOYMENT="myapp"
export DEPLOY_APP_LABEL="app=myapp"
export DEPLOY_NAMESPACE="staging"
```

<a id="example-workflow"></a>

## Workflow နမူနာ

```text
User: /devops-automation:deploy production

Claude:
1. Delegates to deployment-specialist subagent
2. Runs deploy.sh script; the pre-deploy hook first checks kubectl and the cluster connection
3. post-deploy hook waits for pods to be ready
4. Provides deployment summary

Result:
✅ Deployment complete
📦 Version: v2.1.0
🚀 Pods: 3/3 ready
⏱️  Time: 2m 34s
```

---

**Last Updated**: October 18, 2026
**Claude Code Version**: 2.1.302
**Sources**:
- https://code.claude.com/docs/en/plugins
- https://github.com/anthropics/claude-code/releases/tag/v2.1.131
- https://github.com/anthropics/claude-code/releases/tag/v2.1.138
- https://code.claude.com/docs/en/model-config
- https://code.claude.com/docs/en/plugins/cli-reference
- https://code.claude.com/docs/en/plugins/install
**Compatible Models**: Claude Fable 5.2, Claude Fable 5.1, Claude Fable 5, Claude Opus 5.5, Claude Opus 5, Claude Sonnet 5.5, Claude Sonnet 5, Claude Sonnet 4.6, Claude Opus 4.8, Claude Haiku 5.5, Claude Haiku 4.5
