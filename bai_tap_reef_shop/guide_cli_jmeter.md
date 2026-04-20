1. Run CLI Jmeter with gen report
- in folder Jmeter run:
```
sh jmeter -n \
-t /Users/mba0091/Desktop/Jmeter/e2e_reef_shop.jmx \
-l /Users/mba0091/Desktop/Jmeter/qcpts/results.jtl \
-e -o /Users/mba0091/Desktop/Jmeter/qcpts/report

```
/Users/mba0091/Desktop/Jmeter/e2e_reef_shop.jmx -> file test plan
/Users/mba0091/Desktop/Jmeter/qcpts/results.jtl -> file lưu tạm report (tạo trước file trống)
/Users/mba0091/Desktop/Jmeter/qcpts/report -> folder chứa report (folder này phải unit)