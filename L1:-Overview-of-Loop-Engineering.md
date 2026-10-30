## Loop Engineering

Loop Engineering က ဘယ်လို အရေးပါလဲဆိုတာ သိဖို့ အရင်ဆုံး Agent တွေအကြောင်းကို ကြည့်ရအောင်။ 
Agent တွေက ကိုယ်တွေအတွက် အလုပ်လုပ်ပေးနိုင်တယ်။ ဒါပေမယ့် သူတို့နဲ့ချိတ်ထားတဲ့ model တွေ harness system တွေပေါ်မှာ မူတည်သေးတယ်။

ဒီတော့ harness system ကို ဘယ်လိုကောင်းအောင်လုပ်ရမလဲဆို‌တာကတော့ harness loop ထဲ ဘယ်လို ထည့်မလဲဆိုတဲ့ Loop Engineering ပေါ်မူတည်မယ်။

Loop တွေကို အဆင့် 4 ဆင့် သတ်မှတ်လို့ရမယ်။ 

* အခြေခံ model နဲ့ tool ပေါင်းထားတဲ့ loop = **Agent Loop**
* Agent ကနေ ထွက်လာတဲ့ result တွေကို သတ်မှတ်ထားတဲ့ rule rubrics တွေနဲ့ တိုက်စစ်ပြီး မမှန်မချင်း ပြန်ပတ်ခိုင်းမယ့် loop = **Verification Loop**
* Agent ကို Application တွေနဲ့ ချိတ်ပြီး ဟိုဟာနှိပ် ဒါကိုရေး ဒါကို ပြင်ဆိုပြီး အလုပ်တွေ ခိုင်းစားလို့ရမယ့် loop  = **Event-driven Loop**
* Step တခုချင်းစီမှာ ဘာတွေလုပ်ခဲ့တယ် ဘာတွေဖြစ်ခဲ့တယ်ဆိုတာပေါ်မူတည်ပြီး သူ့ကိုယ်သူ ပြန် update လုပ်သွားမယ့် loop = **Hill Climbing/ Learning Loop**

## Agent Loop 
[Illustration](https://app.diagrams.net/?splash=0#G1394HI3BelYY4MvQYLNGWRc7b2no6WfYe#%7B%22pageId%22%3A%22bZSIpE7inyP3tvUjdNE-%22%7D)

1. Model ကနေ tool တွေကို call မယ်။ 
2. tool ကနေ result တွေကို model ဆီ ပြန်ပေးမယ်။ 
3. step 1 နဲ့ 2 ကို ပတ်ချာလည်ပြီးလုပ်ပြီး ပေးထားတဲ့ တာဝန်ပြီးအောင်လုပ်မယ်။ 

ဒီ loop ထဲမှာ ဘာတွေကို Engineering မလဲ? 
1. **Model Selection**
ကိုယ်လုပ်မယ့် task ရဲ့ capacity (context token count, complexity, ...) ပေါ်မူတည်ပြီး model ကို‌ ရွေးချယ်ရမယ်။ ဥပမာ ရိုးရှင်းလွယ်ကူတာအတွက်ဆိုရင် စျေးသက်သာပြီး မြန်တဲ့ model, ပိုရှုပ်တဲ့အလုပ်တွေခိုင်းဖို့ဆို နည်းနည်း ပိုကောင်းတဲ့ model, ...
2. **Tool Selection and Tool Descriptions**
ရိုးရိုးရှင်းရှင်းပါပဲ ကိုယ်ခိုင်းမယ့်အလုပ်နဲ့ ကိုက်ညီမယ့် tool ကို ပေးရမယ်။ tool က ဘယ်လိုအလုပ်လုပ်တယ်၊ ဘယ်လိုသုံးပါဆိုတာတွေအတွက်ကတော့ Prompt Engineering ကို အသုံးချရမှာ‌ပေါ့။ 

## Verification Loop 
[Illustration](https://app.diagrams.net/?splash=0#G1394HI3BelYY4MvQYLNGWRc7b2no6WfYe#%7B%22pageId%22%3A%22lVbySWIAYIW59_2XNE3J%22%7D)

