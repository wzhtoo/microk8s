# `microk8s status`

## 🔎 MicroK8s Status ရှင်းလင်းချက်

### ၁။ Cluster အခြေအနေ (General Status)

```
microk8s is running
high-availability: no
  datastore master nodes: 127.0.0.1:19001
  datastore standby nodes: none
```

- **`microk8s is running`**: ဒါက အရေးအကြီးဆုံးအချက်ပါ။ သင့်ရဲ့ **Kubernetes Cluster (MicroK8s)** ဟာ **အောင်မြင်စွာ လည်ပတ်နေပြီ** ဖြစ်ကြောင်း ဖော်ပြပါတယ်။
- **`high-availability: no`**: သင့် Cluster ကို HA (High Availability) ပုံစံဖြင့် ထည့်သွင်းထားခြင်း မရှိသေးကြောင်း ပြသပါတယ်။ HA ဆိုသည်မှာ Server များ ပျက်စီးသွားသော်လည်း အလုပ် ဆက်လက်လုပ်ဆောင်နိုင်ရန် Server တစ်လုံးထက်မက (Multi-node) အသုံးပြုခြင်းကို ဆိုလိုပါတယ်။
- **`datastore master nodes: 127.0.0.1:19001`**: Cluster ရဲ့ အချက်အလက်တွေ (Pod တွေ၊ Deployment တွေရဲ့ အခြေအနေ) ကို သိမ်းဆည်းထားတဲ့ **Datastore (etcd)** ဟာ သင့်ရဲ့ လက်ရှိစက် (localhost: 127.0.0.1) မှာပဲ Run နေကြောင်း ဖော်ပြပါတယ်။

---

### ၂။ Add-ons များ (Extra Features)

Kubernetes ကို အသုံးပြုတဲ့အခါ **Add-ons** တွေဟာ Cluster ရဲ့ လုပ်ဆောင်နိုင်စွမ်းကို မြှင့်တင်ပေးတဲ့ အပိုဆောင်း ကိရိယာတွေနဲ့ Service တွေပဲ ဖြစ်ပါတယ် (ဥပမာ- Network, Storage, Monitoring)။

#### 🟢 Enabled (အသုံးပြုနေသော) Add-ons များ

သင်ဟာ အောက်ပါ အခြေခံ Service ၄ ခုကို လက်ရှိ အသုံးပြုနေပြီ ဖြစ်ပါတယ်-

| Add-on         | အဓိပ္ပာယ်         | လုပ်ဆောင်ချက်                                                                                                      |
| :------------- | :---------------- | :----------------------------------------------------------------------------------------------------------------- |
| **dns**        | CoreDNS           | **Domain Name System**။ Pod တွေနဲ့ Service တွေဟာ နာမည်နဲ့ အချင်းချင်း ဆက်သွယ်နိုင်အောင် ကူညီပေးပါတယ်။              |
| **ha-cluster** | High Availability | HA ကို **Enable** လုပ်ထားပေမယ့် လက်ရှိမှာ **Single Node** ပဲ ရှိနေတဲ့အတွက် `high-availability: no` လို့ ပြသနေတာပါ။ |
| **helm**       | Helm              | Kubernetes အတွက် **Package Manager** (App Store လိုမျိုး) ဖြစ်ပြီး၊ App တွေကို လွယ်ကူစွာ Deploy လုပ်နိုင်ပါတယ်။    |
| **helm3**      | Helm 3            | Helm ရဲ့ နောက်ဆုံးဗားရှင်း။                                                                                        |

#### 🔴 Disabled (ပိတ်ထားသော) Add-ons များ

အောက်ပါ Add-ons တွေဟာ လက်ရှိမှာ ပိတ်ထားပြီး **သင်လိုအပ်ရင် ဖွင့်နိုင်တဲ့** Service တွေ ဖြစ်ပါတယ်။ လေ့လာမှုအတွက် အရေးပါတဲ့ အချို့ကို ဖော်ပြပေးပါ့မယ်-

| Add-on               | အဓိပ္ပာယ်              | ဘာကြောင့် လိုအပ်လဲ။                                                                                                        |
| :------------------- | :--------------------- | :------------------------------------------------------------------------------------------------------------------------- |
| **dashboard**        | Kubernetes Dashboard   | **Web Interface** နဲ့ Cluster ကို ကြည့်ရှု စီမံခန့်ခွဲနိုင်ဖို့ (စတင်လေ့လာသူများအတွက် အသုံးဝင်သည်)။                        |
| **hostpath-storage** | Storage Class          | Container တွေအတွက် Data သိမ်းဆည်းဖို့ **Disk Space (Volume)** တွေ ဖန်တီးပေးဖို့။                                           |
| **ingress**          | Ingress Controller     | သင့် Application (Service) ကို **ပြင်ပ ကမ္ဘာ** (Browser) ကနေ **Domain Name** သုံးပြီး ဝင်ရောက်နိုင်အောင် လုပ်ဆောင်ပေးဖို့။ |
| **metrics-server**   | Metrics Server         | Cluster အတွင်းက **CPU/Memory** စတဲ့ စွမ်းဆောင်ရည် အချက်အလက်တွေကို စုဆောင်းပေးဖို့။                                         |
| **registry**         | Private Image Registry | သင်ကိုယ်တိုင် Build လုပ်ထားတဲ့ **Docker Image** တွေကို Local မှာ သိမ်းဆည်းထားနိုင်ဖို့။                                    |
