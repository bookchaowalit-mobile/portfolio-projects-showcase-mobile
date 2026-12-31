# SPEC-001 รวมโปรเจกต์ในพอร์ต

เกณฑ์รับงานของสิ่งที่ใช้อยู่จริง เขียนย้อนหลัง 2026-12-31 จาก `PRODUCT.md` และการทดสอบที่มี ไม่ได้เพิ่มความต้องการใหม่

อ่านจากรายการที่ติดมากับแอป ไม่ต่อเซิร์ฟเวอร์

## เกณฑ์รับงาน (acceptance criteria)

| ข้อ | ต้องเป็นจริง | พิสูจน์ด้วย |
|---|---|---|
| AC-01 | ค้นหาพร้อมกรองหมวดได้ | `__tests__/HomeScreen.test.tsx`: "filters by search text and category chip" |
| AC-02 | ต้องตรงทุกคำที่พิมพ์ | `__tests__/showcase.test.ts`: "requires every term and ignores punctuation/case" |
| AC-03 | รายการโปรดยังอยู่หลังเปิดใหม่ | `__tests__/favoritesScreen.test.tsx`: "keeps favourites across sessions and filters to them" |
| AC-04 | ทุกลิงก์เป็น https และไม่ซ้ำ | `__tests__/showcase.test.ts`: "the real catalog has unique slugs and https URLs" |
| AC-05 | ข้อมูลในเครื่องเสียแล้วแอปยังเปิดได้ | `__tests__/persist.test.ts`: "treats missing, corrupt and other-version data as nothing stored" |
| AC-06 | พิมพ์ภาษาอื่นแล้วไม่ขึ้นมาทุกโปรเจกต์ | `__tests__/showcase.test.ts`: "a non-Latin query no longer matches every project" |

## นอกขอบเขต

การตรวจว่าเว็บปลายทางยังเปิดอยู่
