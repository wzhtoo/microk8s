# Global Settings နဲ့ Local Settings

တွေဟာ **Dashboard** ရဲ့ **အသွင်အပြင်**၊ **အလုပ်လုပ်ပုံ** နဲ့ **Users** တွေရဲ့ **Default Behavior** ကို စီမံခန့်ခွဲတဲ့နေရာပါ။


## ⚙️ Kubernetes Dashboard Settings များ

### ၁။ Local Settings (ကိုယ်ပိုင် စီမံခန့်ခွဲမှု)

<img src="../Images/localsetting.png">

**Local Settings** တွေဟာ **သင့်ရဲ့ Browser** မှာသာ သိမ်းဆည်းထားပြီး၊ **အခြား Device** တွေနဲ့ **Synchronize** မလုပ်ပါဘူး။ ဒါကြောင့် **User တစ်ဦးချင်းစီ** အတွက်ပဲ သက်ရောက်မှု ရှိပါတယ်။

| Setting | ရှင်းလင်းချက် |
| :--- | :--- |
| **Theme** | **Dashboard** ရဲ့ **Color Theme** (အဖြူ/အနက်) ကို ရွေးချယ်နိုင်ပါတယ်။ (သင်္ကေတအရ **Dark Theme** ကို ရွေးထားတာ ဖြစ်ပါတယ်)။ |
| **Language** | **Dashboard** မှာ ပြသမယ့် **ဘာသာစကား** (ဥပမာ: English) ကို ရွေးချယ်နိုင်ပါတယ်။ |

### ၂။ Global Settings (Cluster တစ်ခုလုံး စီမံခန့်ခွဲမှု)

**Global Settings** တွေဟာ **Kubernetes ConfigMap** ထဲမှာ သိမ်းဆည်းထားပြီး **Dashboard** ကို ဝင်ရောက်ကြည့်ရှုတဲ့ **User တိုင်း** (Every Instance) အတွက် **သက်ရောက်မှု ရှိပါတယ်**။

<img src="../Images/globalsetting.png">

| Setting | ရှင်းလင်းချက် |
| :--- | :--- |
| **Cluster name** | **Dashboard Title Bar** သို့မဟုတ် **Browser Window Title** မှာ ပြသမယ့် **Cluster ရဲ့ နာမည်**။ |
| **Default namespace** | **User** အသစ်တစ်ယောက် **Login** ဝင်လာတဲ့အခါ **Default** အနေနဲ့ ပြသပေးမယ့် **Namespace**။ **`default`** ကို သတ်မှတ်ထားတာ တွေ့ရပါတယ်။ |
| **Namespace fallback list** | **User** မှာ **Namespace** ကြည့်ရှုခွင့် (Privileges) မရှိရင်တောင် ပြသပေးမယ့် **Namespace စာရင်း**။ **`default`** ကို ထပ်ထည့်ထားတာ တွေ့ရပါတယ်။ |
| **Items per page** | **List View** (ဥပမာ- Pods List) မှာ **တစ်မျက်နှာချင်းစီ** မှာ ပြသမယ့် **Resource အရေအတွက်**။ **10** ခု သတ်မှတ်ထားပါတယ်။ |
| **Labels limit** | **Most Views** တွေမှာ **Label** (Tag) အရေအတွက် ဘယ်နှစ်ခုအထိ **Display** လုပ်မလဲဆိုတာ သတ်မှတ်ခြင်း။ **3** ခု သတ်မှတ်ထားပါတယ်။ |
| **Logs auto-refresh time interval** | **Logs** တွေကို ကြည့်ရှုနေစဉ် **အလိုအလျောက် Refresh** လုပ်မယ့် **အချိန်ကြားကာလ (စက္ကန့်)**။ **5 seconds** သတ်မှတ်ထားပါတယ်။ |
| **Resource auto-refresh time interval** | **Resource Views** တွေ (ဥပမာ- Pods List) ကို **အလိုအလျောက် Refresh** လုပ်မယ့် **အချိန်ကြားကာလ (စက္ကန့်)**။ **5 seconds** သတ်မှတ်ထားပါတယ်။ |
| **Disable access denied notification** | **Access Denied Warnings** တွေကို **Notification Panel** မှာ **ဖျောက်ထားခြင်း**။ (လက်ရှိမှာ **Disable လုပ်ထားခြင်း မရှိပါ**)။
