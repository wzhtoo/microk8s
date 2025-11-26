## ၁။ MicroK8s Basic Concepts & Step-by-Step Guide

MicroK8s ကို စတင်လေ့လာဖို့အတွက် **အဆင့် ၃ ဆင့်** ပါဝင်ပါတယ်-

### အဆင့် ၁: MicroK8s ကို Install လုပ်ခြင်း (WSL Ubuntu တွင်)

သင်ဟာ **WSL Ubuntu** ကို အောင်မြင်စွာ သွင်းထားပြီးသား ဖြစ်လို့၊ **MicroK8s** ကို **Snap Package Manager** ကို သုံးပြီး **အလွန်လွယ်ကူစွာ** သွင်းနိုင်ပါတယ်။

| Step | Command | မှတ်ချက် |
| :--- | :--- | :--- |
| **1. Install** | `sudo snap install microk8s --classic` | **`--classic`** Option က Kubernetes အတွက် လိုအပ်တဲ့ System Access ကို ခွင့်ပြုဖို့ပါ။ |
| **2. Status** | `microk8s status --wait-ready` | **MicroK8s** စတင်ပြီး **Ready** ဖြစ်သည်အထိ စောင့်ပါ။ |
| **3. Access** | `sudo usermod -a -G microk8s $USER` | သင့်ရဲ့ User (`uyanpi`) ကို **MicroK8s Group** ထဲ ထည့်သွင်းပြီး **`sudo` မပါဘဲ** Commands တွေ Run နိုင်အောင် လုပ်ပါ။ |
| **4. Reboot** | `newgrp microk8s` | Command ချက်ချင်း အသက်ဝင်စေရန် Terminal ကို Reload လုပ်ပါ။ |

### အဆင့် ၂: Kubernetes ၏ အဓိက သဘောတရားများ (Concepts)

**MicroK8s** ဟာ **Standard Kubernetes** ရဲ့ **Full Version** ဖြစ်တဲ့အတွက်၊ အရင်ဆုံး **အောက်ပါ Basic Concepts** တွေကို နားလည်ဖို့ လိုအပ်ပါတယ်-

1.  **Node (နုတ်):** Kubernetes Cluster ထဲက **Computer (Server) တစ်လုံး**။ MicroK8s မှာတော့ သင်ရဲ့ **WSL Ubuntu** ကိုယ်တိုင်ဟာ **Single Node Cluster** ဖြစ်ပါတယ်။
2.  **Pod (ပေါ့ဒ်):** **Kubernetes** မှာ Run နေတဲ့ **အသေးဆုံး အစိတ်အပိုင်း**။ **Container တစ်လုံး** (သို့မဟုတ်) **တစ်ခုထက်ပိုတဲ့ Container တွေ** ကို **အတူတကွ** ထားရှိတဲ့ **Wrapper** (အကာအရံ) ဖြစ်ပါတယ် (ဥပမာ- Docker Container)။
3.  **Deployment (ဖြန့်ချမှု):** **Pod တွေ ဘယ်နှစ်ခု Run ရမယ်**၊ ဘယ်လို **Update** လုပ်ရမယ် ဆိုတာကို **Kubernetes** ကို ပြောပြတဲ့ **Configuration**။
4.  **Service (ဝန်ဆောင်မှု):** **External Network** ကနေ (သို့မဟုတ်) Cluster အတွင်းကနေ **Pod တွေဆီကို ဘယ်လို ချိတ်ဆက်ရမယ်** ဆိုတာကို သတ်မှတ်ပေးတဲ့ **Network Access Layer**။

### အဆင့် ၃: Commands များ စတင်လေ့လာခြင်း (Hands-on Practice)

**MicroK8s** သွင်းပြီးပြီဆိုရင် **`kubectl`** (Kubernetes Command Line Tool) ကို အသုံးပြုပြီး စတင်လေ့ကျင့်ရပါမယ်။

| လုပ်ဆောင်ချက် | Command | ရည်ရွယ်ချက် |
| :--- | :--- | :--- |
| **Cluster အခြေအနေ** | `microk8s status` | MicroK8s ရဲ့ **Add-ons** တွေ ဘာတွေ **Enable/Disable** ဖြစ်နေလဲ ကြည့်ရန်။ |
| **Deploy လုပ်ခြင်း** | `microk8s kubectl create deployment my-web-app --image=nginx` | **NGINX Web Server** ပါတဲ့ **Deployment** တစ်ခုကို **Single Pod** အဖြစ် စတင်ရန်။ |
| **Running Pod များ ကြည့်ရန်** | `microk8s kubectl get pods` | သင် Deploy လုပ်ထားတဲ့ **Pod** တွေ **Run နေလား** စစ်ဆေးရန်။ |
| **Service Expose လုပ်ခြင်း** | `microk8s kubectl expose deployment my-web-app --type=NodePort --port=80` | **Web App** ကို **Network** ကနေ **Access** ရဖို့ **Service** တစ်ခု ဖန်တီးရန်။ |
