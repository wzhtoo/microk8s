# Dashboard Enable 

### အဆင့် (၁) - Dashboard ကို ဖွင့်ပါ (Enable)

ပထမဆုံး Dashboard system ကို အလုပ်လုပ်အောင် အရင်ဖွင့်ရပါမယ်။

```bash
microk8s enable dashboard
```

*(ဒီအဆင့်မှာ system က လိုအပ်တဲ့ file တွေ download ဆွဲနေမှာမို့ ခဏစောင့်ပေးပါ။ `Done` ဆိုပြီး ပေါ်လာရင် ရပါပြီ)*

-----

### အဆင့် (၂) - Proxy ဖွင့်ပြီး Token ယူပါ

Dashboard က လုံခြုံရေးအရ Token (သော့တံ) မရှိဘဲ ဝင်လို့မရပါဘူး။ Token ရဖို့နဲ့ ဝင်ရမယ့် လိပ်စာရဖို့ ဒီ command ကို run ပါ။

```bash
microk8s dashboard-proxy
```

**သတိပြုရန် -** ဒီ Command ကို run လိုက်ရင် Terminal က **ရပ်မသွားပါဘူး**။ blinking cursor (မှိတ်တုတ်မှိတ်တုတ်) နဲ့ run နေပါလိမ့်မယ်။ အဲ့ဒါ ပုံမှန်ပါပဲ။ အဲ့ဒီ Terminal ကို **မပိတ်လိုက်ပါနဲ့**။

Terminal မှာ အောက်ပါအတိုင်း စာတွေ ပေါ်လာပါလိမ့်မယ် (ဥပမာပြထားခြင်း ဖြစ်သည်) -

> `Dashboard will be available at https://127.0.0.1:10443`
> `Use the following token to login:`
> **`eyJhbGciOiJSUzI1NiIsImtpZCI6IiJ9...`** (စာလုံးအရှည်ကြီး)

အဲ့ဒီ **Token စာလုံးအရှည်ကြီး** (ey နဲ့စလေ့ရှိပါတယ်) ကို Copy ကူးထားပါ။

-----

### အဆင့် (၃) - Browser တွင် ဖွင့်ခြင်း

၁။ Browser (Chrome/Firefox) မှာ **`https://127.0.0.1:10443`** လို့ ရိုက်ထည့်ပါ။

**အရေးကြီးသော အချက် (Security Warning)**
Browser မှာ **"Your connection is not private"** သို့မဟုတ် **"Potential Security Risk"** ဆိုပြီး အနီရောင် Warning ပြပါလိမ့်မယ်။ စိတ်မပူပါနဲ့။ ဒါက ကိုယ့်စက်ထဲမှာ run တာမို့လို့ SSL certificate အစစ်မရှိလို့ ပြတာပါ။

  * **Chrome:** `Advanced` ကိုနှိပ်ပြီး `Proceed to 127.0.0.1 (unsafe)` ကို နှိပ်ပါ။
  * **Firefox:** `Advanced` -\> `Accept the Risk and Continue` ကို နှိပ်ပါ။

၂။ **Login Screen** ပေါ်လာရင် ခုနက ကူးထားတဲ့ **Token** ကို Paste လုပ်ပြီး **Sign In** နှိပ်လိုက်ပါ။

ဒါဆိုရင် လှပတဲ့ Kubernetes Dashboard ကို မြင်ရပါလိမ့်မယ်။ ဘယ်ဘက်ခြမ်းက Menu တွေထဲက `Deployments` သို့မဟုတ် `Pods` ကို နှိပ်ကြည့်ရင် run ထားတဲ့ `my-web-app` ကို တွေ့ရပါလိမ့်မယ်။

# Kubernetes Dashboard**

<img src="./image/Dashboard.png">

Kubernetes ကို Command Line (စာသား) နဲ့တင်မကဘဲ Graphic (ရုပ်ပုံ) နဲ့ပါ ထိန်းချုပ်နိုင်သွားပါပြီ။ Dashboard မှာ `Workloads` \> `Pods` အောက်ကို ဝင်ကြည့်ရင် စောစောက ဖန်တီးခဲ့တဲ့ `my-web-app` ကို တွေ့ရပါလိမ့်မယ်။

-----

### လက်ရှိ စမ်းသပ်မှုကို အဆုံးသတ်ခြင်း (Clean Up)

စမ်းသပ်လို့ ပြီးသွားပြီဆိုတော့ ကွန်ပျူတာပေါ့ပါးသွားအောင် မလိုတော့တဲ့ Test Service တွေကို ပြန်ဖျက်ပြီး၊ Dashboard ကို ပိတ်သိမ်းတဲ့ နည်းလမ်းလေးပါ။

**၁။ Running Proxy ကို ရပ်တန့်ခြင်း**
Dashboard ဖွင့်ထားတဲ့ Terminal မှာ **`Ctrl + C`** ကို နှိပ်လိုက်ပါ။ ဒါဆိုရင် Command ရပ်သွားပြီး မူလ Terminal (`uyanpi@WinZawHtoo:~$`) ကို ပြန်ရောက်သွားပါလိမ့်မယ်။

**၂။ စမ်းထားသော Web App ကို ပြန်ဖျက်ခြင်း**
စောစောက စမ်းထားတဲ့ Nginx Application တွေကို ပြန်ဖျက်ပါမယ်။

```bash
microk8s kubectl delete service my-web-app
microk8s kubectl delete deployment my-web-app
```

**၃။ (စိတ်ကြိုက်) Dashboard ကို ပြန်ပိတ်ခြင်း**
RAM သက်သာချင်ရင် Dashboard ကို ပြန်ပိတ်ထားလို့ရပါတယ်။ (နောက်တစ်ခါ ပြန်သုံးချင်မှ `enable` ပြန်လုပ်ရုံပါပဲ)။

```bash
microk8s disable dashboard
```

-----

ဒီအဆင့်ထိဆိုရင် MicroK8s ကို Install လုပ်တာ၊ App တစ်ခု run တာ၊ Dashboard ကြည့်တာ၊ ပြန်ဖျက်တာတွေ အကုန်စုံသွားပါပြီ။
