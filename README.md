# تحليل تسليمات وطلبيات ايرباص 2026 ✈️

مشروع تحليل بيانات لطائرات ايرباص المدنية، ضمن معسكر البيانات في نادي Ctrl+A.

## السؤال التحليلي
أي طرازات ايرباص عليها أعلى طلب في 2026، وكم سنة بتنتظر شركة طيران سعودية لين تستلم لو طلبت اليوم؟

## المصدر
بيانات رسمية من ايرباص: Orders & Deliveries (إصدار أكتوبر 2026، البيانات إلى 31 أكتوبر 2026)
- https://www.airbus.com/en/products-services/commercial-aircraft/orders-and-deliveries
- مواصفات الطرازات: https://www.airbus.com/en/products-services/commercial-aircraft/passenger-aircraft

## الأدوات
Excel (تنظيف) ← Power BI (Power Query + DAX + داشبورد) ← عرض تقديمي

## الأرقام الرئيسية
| المؤشر | القيمة |
|---|---|
| طائرات مُسلّمة 2026 | 621 |
| حصة عائلة A320 | 77.8% |
| حصة التسليم عبر شركات التأجير | 22.1% |
| الطائرات المتبقية للتسليم (Backlog) | 9,436 |
| سنوات تصفية الـ Backlog بوتيرة 2025 | 11.9 |

## التنظيف
624 سطر خام ← 606 سطر نظيف (= 621 طائرة): حذف 18 تكرار، تحويل 25 تاريخ نصي، توحيد 40 اسم طراز و30 منطقة، تصحيح 30 مسافة/حالة أحرف، تعبئة 8 خانات كمية فارغة.

## الداشبورد
![Dashboard](images/dashboard.jpg)

## الملفات
| المسار | المحتوى |
|---|---|
| `data/Ghali_Data.xlsx` | البيانات بعد التجهيز + المصدر + سجل التنظيف |
| `data/Airbus_Deliveries_2026_raw.xlsx` | البيانات الخام قبل التنظيف |
| `powerbi/Airbus_Dashboard.pbix` | لوحة Power BI |
| `powerbi/DAX.txt` | معادلات DAX |
| `powerbi/airbus-theme.json` | ثيم الألوان |
| `presentation/Ghali_Presentation.pdf` | العرض التقديمي |

---
غالي معن · علم البيانات، جامعة أم القرى · [GitHub](https://github.com/GhaliM08)
