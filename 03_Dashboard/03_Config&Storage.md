# Config and Storage

## 💾 Config and Storage Objects များ

### ၁။ Config Maps (Configuration Maps)

* **အဓိပ္ပာယ်:** **Application** အတွက် လိုအပ်တဲ့ **Non-Sensitive (လုံခြုံမှုမလိုတဲ့) Configuration Data** တွေကို **Key-Value Pair** အနေနဲ့ သိမ်းဆည်းတဲ့ Object ဖြစ်ပါတယ်။
* **ရည်ရွယ်ချက်:** **Application Code** ကို **Configuration** ကနေ **သီးခြား ခွဲထုတ်** ခြင်းဖြင့် **Reusability** (ပြန်လည် အသုံးပြုနိုင်မှု) ကို မြှင့်တင်ပါတယ် (ဥပမာ- Database Connection String, Log Level, Environment Variables)။
* **အသုံးပြုပုံ:** Pod တွေဟာ **ConfigMap** ကို **Environment Variables** (သို့မဟုတ်) **Volume** (File) အနေနဲ့ **Mount** (ချိတ်ဆက်) လုပ်ပြီး အသုံးပြုပါတယ်။
* **နမူနာ:** Web App ရဲ့ `PORT=8080` ဆိုတဲ့ Setting ကို သိမ်းထားခြင်း။

### ၂။ Secrets (လျှို့ဝှက်ချက်များ)

* **အဓိပ္ပာယ်:** **Application** အတွက် လိုအပ်တဲ့ **Sensitive (လုံခြုံမှုလိုအပ်တဲ့) Data** တွေကို **Encrypted (ကုဒ်ဝှက်ထားသော)** ပုံစံနဲ့ သိမ်းဆည်းတဲ့ Object ဖြစ်ပါတယ်။
* **ရည်ရွယ်ချက်:** **Password များ**၊ **API Keys များ**၊ **TLS Certificates များ** (HTTPS အတွက်) လိုမျိုး အရေးကြီးတဲ့ အချက်အလက်တွေကို Code ထဲမှာ ထည့်သွင်းခြင်းမရှိဘဲ လုံခြုံစွာ ကိုင်တွယ်ဖို့အတွက် ဖြစ်ပါတယ်။
* **အသုံးပြုပုံ:** **ConfigMap** လိုပဲ **Volume** (File) အနေနဲ့ဖြစ်စေ၊ **Environment Variable** အနေနဲ့ဖြစ်စေ **Pod** တွေဆီကို ထည့်သွင်းပေးပါတယ်။
* **နမူနာ:** Database ရဲ့ `DB_USERNAME` နဲ့ `DB_PASSWORD` ကို သိမ်းထားခြင်း။

### ၃။ Persistent Volume Claims (PVCs) (တည်မြဲသော Volume တောင်းဆိုမှုများ)

* **အဓိပ္ပာယ်:** **Pod** တွေဟာ **Storage** ကို တိုက်ရိုက် တောင်းဆိုတာ မလုပ်ဘဲ၊ **PVC** (Claim) ကို အသုံးပြုပြီး **Storage** ကို **တောင်းဆိုပါတယ်**။
* **ရည်ရွယ်ချက်:** **Pod** တွေဟာ **Data** ကို သိမ်းဆည်းဖို့အတွက် **Specific Size** နဲ့ **Access Mode** (ဥပမာ- Read/Write) တွေကို **Kubernetes** ကို တောင်းဆိုတာ ဖြစ်ပါတယ်။ **Pod ပျက်သွားရင်တောင် Data မပျက်စီးအောင်** အာမခံပါတယ် (Stateful Sets များအတွက် အရေးကြီးသည်)။
* **Analogy:** **PVC** ဆိုတာဟာ **အသုံးပြုသူ** (Pod) က **"ကျွန်တော် 100GB လိုချင်တယ်"** လို့ **တောင်းဆိုခြင်း** ဖြစ်ပါတယ်။

### ၄။ Storage Classes (သိုလှောင်မှု အဆင့်များ)

* **အဓိပ္ပာယ်:** **Storage ရဲ့ အမျိုးအစား** နဲ့ **Quality** ကို သတ်မှတ်ပေးတဲ့ Object ဖြစ်ပါတယ်။
* **ရည်ရွယ်ချက်:** **Storage** ကို **Dynamic Provisioning** (အလိုအလျောက် ဖန်တီးပေးခြင်း) လုပ်ဖို့အတွက်။ **PVC** က Storage တောင်းဆိုတဲ့အခါ၊ **Storage Class** က **Cloud Platform** (သို့မဟုတ်) **Local Disk** ပေါ်မှာ **Storage အသစ်** တစ်ခုကို **အလိုအလျောက်** ဖန်တီးပေးပါတယ်။
* **Analogy:** **Storage Class** ဆိုတာ **"High Speed SSD Storage"** လား၊ **"Standard HDD Storage"** လားဆိုတာကို **Kubernetes** ကို ပြောပြတဲ့ **Policy** ဖြစ်ပါတယ်။

---

**အချုပ်အားဖြင့်:** **ConfigMaps** နဲ့ **Secrets** က **Configuration** ကို ကိုင်တွယ်ပြီး၊ **PVCs** နဲ့ **Storage Classes** က **တည်မြဲသော Data (Persistent Data)** များကို စီမံခန့်ခွဲပါတယ်။
