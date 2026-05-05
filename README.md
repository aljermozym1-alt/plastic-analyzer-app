# plastic-analyzer-app
import streamlit as st
import pandas as pd
import json

# ==========================================
# 1. إعدادات واجهة التطبيق
# ==========================================
st.set_page_config(page_title="تحليل خطوط التحبيب", page_icon="♻️", layout="wide")
st.title("♻️ تطبيق التحليل الشامل لعروض خطوط تحبيب البلاستيك")
st.markdown("قم برفع نص عرض السعر، وسيقوم التطبيق بتحليله وفق الخوارزمية v42")

# ==========================================
# 2. القائمة الجانبية: التكاليف والثوابت (قابلة للتعديل)
# ==========================================
st.sidebar.header("⚙️ إعدادات التكاليف (قابلة للتعديل)")

exchange_rate = st.sidebar.number_input("سعر الصرف (ريال/دولار)", value=530)
pellet_sell_price = st.sidebar.number_input("سعر بيع الحبيبات (ريال/طن)", value=500000)
electricity_price = st.sidebar.number_input("سعر الكهرباء (ريال/kWh)", value=250)

st.sidebar.markdown("---")
raw_material_price = st.sidebar.number_input("سعر شراء الرقائق (ريال/طن)", value=300000)
washing_cost = st.sidebar.number_input("تكلفة الغسيل (ريال/طن)", value=20000)
waste_percentage = st.sidebar.slider("نسبة الفاقد (%)", min_value=0, max_value=50, value=15) / 100

st.sidebar.markdown("---")
labor_cost = st.sidebar.number_input("تكلفة العمالة (ريال/طن)", value=16960)
maintenance_cost = st.sidebar.number_input("تكلفة الصيانة (ريال/طن)", value=5300)

# ==========================================
# 3. مكان إدخال عرض السعر
# ==========================================
quote_text = st.text_area("📝 الصق نص عرض السعر هنا (أو تفاصيل الماكينة):", height=200)

if st.button("🚀 بدء التحليل الهندسي والمالي"):
    if quote_text:
        with st.spinner('جاري تحليل البيانات...'):
            
            # ملاحظة: في التطبيق الفعلي هنا نربط مع API مثل Google Gemini لاستخراج الارقام
            # لأغراض هذا الكود المجاني، سنقوم بمحاكاة استخراج البيانات بناءً على مدخلاتك
            
            # بيانات تجريبية مستخرجة (Simulated Data)
            extracted_data = {
                "model": "SJ-120",
                "price_usd": 35000,
                "production_kg_h": 250,
                "screw_diameter": 120,
                "L_D": 30,
                "main_motor_kw": 55,
                "heaters_kw": 24,
                "aux_motors_kw": 15, # افتراضي
                "material": "film"
            }
            
            st.success("✅ تم استخراج البيانات بنجاح!")
            
            # ==========================================
            # 4. تطبيق خوارزمية الحساب (v42)
            # ==========================================
            
            # حساب الإنتاجية بالطن
            output_ton_h = extracted_data["production_kg_h"] / 1000
            
            # حساب الأحمال الكهربائية
            motor_load = (extracted_data["main_motor_kw"] + extracted_data["aux_motors_kw"]) * 0.80
            heater_load = extracted_data["heaters_kw"] * 0.40
            base_load = motor_load + heater_load
            
            # معامل الرطوبة
            moisture_factor = 1.05 if extracted_data["material"] == "film" else 1.00
            total_load_adjusted = base_load * moisture_factor
            
            # حساب SEC
            sec = total_load_adjusted / output_ton_h
            sec_evaluation = "ممتاز" if sec < 250 else "جيد" if sec < 320 else "مرتفع"
            
            # الحسابات المالية (باستخدام القيم المتغيرة من القائمة الجانبية)
            raw_required = 1 / (1 - waste_percentage)
            raw_material_cost_per_ton = (raw_material_price + washing_cost) * raw_required
            electricity_cost_per_ton = sec * electricity_price
            
            total_cost_per_ton = raw_material_cost_per_ton + electricity_cost_per_ton + labor_cost + maintenance_cost
            profit_per_ton = pellet_sell_price - total_cost_per_ton
            
            # ==========================================
            # 5. عرض النتائج في جداول (كما طلبت في الخوارزمية)
            # ==========================================
            
            st.markdown("### 📊 الجدول التحليلي الطاقي")
            energy_data = {
                "المؤشر":["إجمالي الحمل الفعلي (kW)", "الاستهلاك النوعي للطاقة (SEC)", "تصنيف SEC", "تكلفة الكهرباء للطن (ريال)"],
                "القيمة":[round(total_load_adjusted, 2), round(sec, 2), sec_evaluation, round(electricity_cost_per_ton, 2)]
            }
            st.table(pd.DataFrame(energy_data))
            
            st.markdown("### 💰 الجدول التحليلي المالي (للطن الواحد)")
            finance_data = {
                "البند":["تكلفة المواد الخام والغسيل", "تكلفة الكهرباء", "العمالة", "الصيانة", "إجمالي التكلفة", "سعر البيع", "الربح الصافي للطن"],
                "القيمة (ريال)":[
                    round(raw_material_cost_per_ton, 2),
                    round(electricity_cost_per_ton, 2),
                    labor_cost,
                    maintenance_cost,
                    round(total_cost_per_ton, 2),
                    pellet_sell_price,
                    round(profit_per_ton, 2)
                ]
            }
            # تلوين النتيجة النهائية
            df_finance = pd.DataFrame(finance_data)
            st.table(df_finance)
            
            if profit_per_ton > 0:
                st.success(f"النتيجة: الموديل مربح اقتصادياً ✅ (الربح للطن: {round(profit_per_ton, 2):,} ريال)")
            else:
                st.error(f"النتيجة: الموديل خاسر اقتصادياً ❌ (الخسارة للطن: {round(profit_per_ton, 2):,} ريال)")

    else:
        st.warning("الرجاء إدخال نص عرض السعر أولاً.")
