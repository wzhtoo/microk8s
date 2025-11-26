# Web Application တစ်ခုကို **ဖန်တီးတာ၊ စစ်ဆေးတာ နဲ့ အပြင်ကလှမ်းခေါ်လို့ရအောင် လမ်းဖွင့်ပေးခြင်း**

```bash
uyanpi@WinZawHtoo:~$ microk8s kubectl create deployment my-web-app --image=nginx
deployment.apps/my-web-app created
uyanpi@WinZawHtoo:~$ microk8s kubectl get pods
NAME                          READY   STATUS    RESTARTS   AGE
my-web-app-794f9b4b5d-pmt5b   1/1     Running   0          27s
uyanpi@WinZawHtoo:~$ microk8s kubectl expose deployment my-web-app --type=NodePort --port=80
service/my-web-app exposed
uyanpi@WinZawHtoo:~$
```

### ၁။ Deployment ဖန်တီးခြင်း

```bash
microk8s kubectl create deployment my-web-app --image=nginx
```

**ဘာလုပ်လိုက်တာလဲ:**
ဒီအဆင့်က **"အလုပ်သမား ခန့်လိုက်တာ"** နဲ့ တူပါတယ်။

  * `create deployment`: Application အသစ်တစ်ခု တည်ဆောက်မယ်။
  * `my-web-app`: အဲ့ဒီ Application ကို နာမည်ပေးလိုက်တာပါ။
  * `--image=nginx`: ဘယ်ဆော့ဖ်ဝဲကို သုံးမလဲဆိုတာ ညွှန်ပြတာပါ။ ဒီမှာတော့ **Nginx** (Web Server) ကို သုံးထားပါတယ်။

**ရလဒ်:** MicroK8s က Nginx ဆော့ဖ်ဝဲကို Download ဆွဲပြီး အဆင်သင့်ပြင်ထားလိုက်ပါပြီ။

-----

### ၂။ Pods ကို စစ်ဆေးခြင်း

```bash
microk8s kubectl get pods
```

**ဘာလုပ်လိုက်တာလဲ:**
ဒါက **"အလုပ်သမား အလုပ်ဆင်းရဲ့လား လိုက်စစ်တာ"** ပါ။

  * **Pod** ဆိုတာ Kubernetes မှာ အသေးဆုံး အစိတ်အပိုင်း (Container) ပါ။ ခုနက ဖန်တီးလိုက်တဲ့ `my-web-app` run နေတဲ့ နေရာပေါ့။
  * **ရလဒ် (`Running`)**: `Running` နဲ့ `1/1` လို့ ပြနေတာက အလုပ်သမား (Application) က အဆင်သင့်ဖြစ်နေပြီ၊ အလုပ်လုပ်နေပြီ လို့ ဆိုလိုတာပါ။

-----

### ၃။ Service ဖွင့်ပေးခြင်း (အရေးကြီးဆုံးအပိုင်း)

```bash
microk8s kubectl expose deployment my-web-app --type=NodePort --port=80
```

**ဘာလုပ်လိုက်တာလဲ:**
ဒါက **"ဧည့်ကြိုကောင်တာ ဖွင့်လိုက်တာ"** နဲ့ တူပါတယ်။

  * Application (Pod) တွေက ပုံမှန်ဆို အခန်းပိတ်နေသလိုမျိုး အပြင်ကနေ ဝင်ကြည့်လို့ မရပါဘူး။
  * `expose`: အပြင်ကနေ ဝင်ကြည့်လို့ရအောင် လမ်းဖွင့်ပေးလိုက်တာပါ။
  * `--type=NodePort`: အစ်ကို့ကွန်ပျူတာ (`WinZawHtoo`) ရဲ့ Port တစ်ခုခုကနေတဆင့် ဝင်မယ်လို့ ပြောတာပါ။
  * `--port=80`: Nginx ရဲ့ အတွင်းပိုင်း Port 80 ကို ချိတ်မယ်လို့ ပြောတာပါ။

-----

### အနှစ်ချုပ်

အခု အစ်ကိုလုပ်လိုက်တဲ့ အဆင့်တွေကို ပုံဖော်ကြည့်မယ်ဆိုရင် -

1.  Nginx ဝဘ်ဆိုက်တစ်ခုကို Run ခိုင်းလိုက်တယ်။ (Deployment)
2.  Run နေလားဆိုတာ စစ်ဆေးလိုက်တယ်။ (Get Pods)
3.  အပြင်ကနေ လှမ်းကြည့်လို့ရအောင် တံခါးဖွင့်ပေးလိုက်တယ်။ (Expose)

### နောက်တစ်ဆင့် (လက်တွေ့ ဝင်ကြည့်ရန်)

အခု တံခါးဖွင့်လိုက်ပေမဲ့ **"ဘယ်နံပါတ်ပေါက် (Port) ကနေ ဝင်ရမလဲ"** ဆိုတာ မသိသေးပါဘူး။ `NodePort` က Port နံပါတ်တစ်ခုကို ကျပန်း (Random) သတ်မှတ်ပေးလိုက်လို့ပါ။

အဲ့ဒီ Port နံပါတ်ကို သိချင်ရင် အောက်က Command ကို run ကြည့်ပါ။

```bash
microk8s kubectl get services
```

အဲ့ဒီမှာ `my-web-app` ဘေးက `PORT(S)` ဆိုတဲ့နေရာမှာ `80:xxxxx/TCP` ဆိုပြီး တွေ့ပါလိမ့်မယ်။ `xxxxx` နေရာက ဂဏန်း (ဥပမာ - 31234) က Browser မှာ ရိုက်ထည့်ရမယ့် Port ပါ။

အဲ့ဒီ `get services` command လေး ရိုက်ပြီး ထွက်လာတဲ့အဖြေကို ပြပေးရင် Browser ကနေ ခေါ်ပါမယ်။

```bash
uyanpi@WinZawHtoo:~$ microk8s kubectl get services
NAME         TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE
kubernetes   ClusterIP   10.152.183.1    <none>        443/TCP        48m
my-web-app   NodePort    10.152.183.54   <none>        80:31333/TCP   19m
uyanpi@WinZawHtoo:~$
```
Service က ကောင်းကောင်း အလုပ်လုပ်နေပါပြီ။

အရေးကြီးတဲ့ အချက်အလက်က ဒီနေရာမှာပါ - `80:31333/TCP`

ဒါရဲ့ အဓိပ္ပာယ်က -

1.  **`80`** ဆိုတာ Nginx (Application) ရဲ့ **အတွင်းပေါက်** ပါ။
2.  **`31333`** ဆိုတာ အပြင်ကနေ ဝင်ရမယ့် **အပြင်ပေါက်** ပါ။

အခု Application ကို စမ်းကြည့်ဖို့ အောက်ပါနည်းလမ်းနှစ်ခုထဲက တစ်ခုခုကို သုံးနိုင်ပါတယ်။

### နည်းလမ်း (၁) - Web Browser ဖြင့် ကြည့်ရန်

ကွန်ပျူတာထဲက Browser (Chrome, Firefox, Edge) တစ်ခုခုကို ဖွင့်ပြီး အောက်ပါ လိပ်စာကို ရိုက်ထည့်လိုက်ပါ။

**`http://localhost:31333`**

ဒါဆိုရင် "Welcome to nginx\!" ဆိုတဲ့ စာမျက်နှာကို တွေ့ရပါလိမ့်မယ်။

### နည်းလမ်း (၂) - Command Line ဖြင့် စစ်ဆေးရန်

Terminal မှာပဲ အောက်က command ကို ရိုက်ပြီး စစ်လို့ရပါတယ်။

```bash
curl http://localhost:31333
```

HTML ကုဒ်တွေ (စာတွေအများကြီး) ထွက်လာရင် အောင်မြင်ပါတယ်ခင်ဗျ။ 

```html
uyanpi@WinZawHtoo:~$ curl http://localhost:31333
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<style>
html { color-scheme: light dark; }
body { width: 35em; margin: 0 auto;
font-family: Tahoma, Verdana, Arial, sans-serif; }
</style>
</head>
<body>
<h1>Welcome to nginx!</h1>
<p>If you see this page, the nginx web server is successfully installed and
working. Further configuration is required.</p>

<p>For online documentation and support please refer to
<a href="http://nginx.org/">nginx.org</a>.<br/>
Commercial support is available at
<a href="http://nginx.com/">nginx.com</a>.</p>

<p><em>Thank you for using nginx.</em></p>
</body>
</html>
uyanpi@WinZawHtoo:~$
```

**စမ်းသပ်မှု အောင်မြင်သွားပါပြီ။**

`curl` command ရိုက်လိုက်တဲ့အခါ မြင်ရတဲ့ `<DOCTYPE html>` အစရှိတဲ့ ကုဒ်တွေဟာ Nginx Web Server ကနေ ပြန်ပို့လိုက်တဲ့ **"Welcome Page"** ပါပဲ။ Terminal (Command Line) မှာမို့လို့ ဒီဇိုင်းပုံစံ မပေါ်ဘဲ ကုဒ်တွေပဲ ပေါ်နေတာပါ။

အခု ဖြစ်ပျက်သွားတဲ့ လုပ်ငန်းစဉ်ကို ပုံနဲ့ မြင်ကြည့်ရအောင်ပါ။

စမ်းသပ်မှုမှာ အဆင့် (၃) ဆင့်လုံး အောင်မြင်တယ်လို့ ဆိုလိုပါတယ် -

1.  **Pod:** Nginx application ကောင်းကောင်း run နေတယ်။
2.  **Service:** `31333` ပေါက်ကနေ ဝင်လာတဲ့ အဆက်အသွယ်ကို လက်ခံနေတယ်။
3.  **Network:** အပြင်ကနေ အတွင်းထဲထိ လမ်းကြောင်း ပွင့်သွားပြီ။

-----

### နောက်တစ်ဆင့် ဘာဆက်လုပ်မလဲ?

အခြေခံသဘောတရား ရသွားပြီဆိုတော့ စမ်းထားတာတွေကို **ပြန်ဖျက် (Clean Up)** မလား၊ ဒါမှမဟုတ် **Dashboard** ဘက်ကို သွားမလားခင်ဗျ?

**၁။ စမ်းထားတာတွေကို ပြန်ဖျက်ချင်ရင် (Clean Up)**
Kubernetes မှာ ဖန်တီးထားတာတွေကို ပြန်ဖျက်ဖို့က လွယ်ပါတယ်။ `delete` command သုံးလိုက်ရုံပါပဲ။

```bash
microk8s kubectl delete service my-web-app
microk8s kubectl delete deployment my-web-app
```

**၂။ Dashboard (Graphic Interface) ကို သွားချင်ရင်**
Command တွေချည်းပဲ ရိုက်ရတာ များနေပြီဆိုရင် မျက်နှာပြင်နဲ့ လှလှပပ မြင်ရမယ့် Dashboard ကို ဆက်သွားလို့ရပါတယ်။
