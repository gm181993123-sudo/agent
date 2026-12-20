# إضافات سكربت أكاديمية ICT — معدّلة على كود Mai الطويل بالحرف (2026-12-16)

قواعد: كل خطوة في الكود الطويل بس (مش كود إنشاء تبويبات الشيت).
قبل لصق أي قطعة ابحثي بـ Ctrl+F عن اسمها — لو موجودة متلصقيهاش تاني.
لو سطر البحث مش موجود بالحرف وقفي وابعتِي سكرين شوت.
في الآخر: Publish ← New version على نفس الـ deployment بس —
من غير setupPolling ومن غير setupTelegramWebhook.

---

## الخطوة ١ — الخرائط والمساعدات

ابحثي عن السطر ده:

```javascript
  resize_keyboard: true
};
```

(ده آخر سطر في PARENT_MAIN_MENU) والصقي بعده على طول:

```javascript
var ACTIVITY_SHEET = {
  'login': 'سجل_الدخول',
  'lesson': 'تقدم_الدروس',
  'exam': 'نتائج_الامتحانات',
  'mistake': 'دفتر_الأخطاء',
  'mastery': 'خريطة_الإتقان',
  'challenge': 'التحديات',
  'homework': 'تسليم_الواجبات',
  'parent_message': 'رسائل_أولياء_الأمور'
};
var KIND_TO_SHEET = {
  'login': 'سجل_الدخول',
  'exam': 'نتائج_الامتحانات',
  'essay': 'نتائج_الامتحانات',
  'gate': 'تقدم_الدروس',
  'lesson': 'تقدم_الدروس',
  'check': 'تقدم_الدروس',
  'code': 'تقدم_الدروس',
  'mistake': 'دفتر_الأخطاء',
  'skill': 'خريطة_الإتقان',
  'homework': 'الواجبات',
  'hwgrade': 'تسليم_الواجبات',
  'challenge': 'التحديات',
  'content': 'لوحة_المؤشرات',
  'agent': 'لوحة_المؤشرات',
  'schedule': 'لوحة_المؤشرات',
  'notification': 'لوحة_المؤشرات',
  'drafts': 'لوحة_المؤشرات',
  'settings': 'لوحة_المؤشرات',
  'account': 'الطلاب'
};
function cairoNow_(provided) {
  if (provided) return String(provided);
  return Utilities.formatDate(new Date(), 'Africa/Cairo', 'yyyy-MM-dd HH:mm:ss');
}
function tgDelivered_(res) { return !!(res && res.ok === true); }
function verifyLinkChat_(chatId, roleLabel) {
  var res = sendTelegramMessage(chatId, '🔎 رسالة تحقق من ربط أكاديمية ICT — بنتأكد إن تيليجرامك (' + roleLabel + ') بيستقبل رسائل المنصة فعلًا قبل ما نعتمد الربط. لو وصلتك الرسالة دي يبقى الربط شغال ✅');
  return tgDelivered_(res);
}
```

## الخطوة ٢ — sendTelegramMessage ترجّع نتيجة الوصول

ابحثي عن `function sendTelegramMessage(chatId, text, keyboard) {`
واستبدلي جسمها كله (من السطر ده لحد قوس الإغلاق `}` اللي قبل
التعليق اللي بيبدأ بـ `// (تلقائي)`) بده:

```javascript
function sendTelegramMessage(chatId, text, keyboard) {
  if (chatId === undefined || chatId === null || String(chatId) === "") return null;
  const url = "https://api." + "telegram.org/bot" + TELEGRAM_TOKEN + "/sendMessage";
  const payload = { chat_id: chatId, text: text };
  if (keyboard) payload.reply_markup = keyboard;
  var res = UrlFetchApp.fetch(url, { method: "post", contentType: "application/json", payload: JSON.stringify(payload), muteHttpExceptions: true });
  try { return JSON.parse(res.getContentText()); } catch (e) { return null; }
}
```

## الخطوة ٣ — تحقق قبل حفظ ربط المعلم

ابحثي عن السطر ده جوه linkTeacherByCode:

```javascript
  saveTeacherChatId(ss, chatId);
```

والصقي قبله على طول:

```javascript
  if (!verifyLinkChat_(chatId, 'المعلم المشرف')) {
    sendTelegramMessage(chatId, '⚠️ ما قدرناش نتأكد إن رسائل البوت بتوصل لتيليجرامك، فالربط ما اتحفظش. اتأكد إنك مش حاظر البوت وابعتي كود المعلم تاني.');
    return false;
  }
```

## الخطوة ٤ — تحقق قبل حفظ ربط الطالب

ابحثي عن السطر ده:

```javascript
            saveStudentChatId(ss, pending.code, chatId);
```

والصقي قبله على طول:

```javascript
            if (String(info.studentChatId || "") !== String(chatId) && !verifyLinkChat_(chatId, 'الطالب')) {
              sendTelegramMessage(chatId, '⚠️ ما قدرناش نتأكد إن رسائل البوت بتوصل لتيليجرامك، فالربط ما اتحفظش. اتأكد إنك مش حاظر البوت وافتح رابط الربط من المنصة تاني.', { remove_keyboard: true });
              return ContentService.createTextOutput("OK");
            }
```

## الخطوة ٥ — تحقق قبل اعتماد موافقة ولي الأمر

ابحثي عن السطرين دول (في جزء callback_query):

```javascript
      if (currentInfo && (currentInfo.status === "موافق ومفعّل" || currentInfo.status === "مرفوض من ولي الأمر")) {
        return ContentService.createTextOutput("OK");
      }
```

والصقي بعدهم على طول (قبل سطر editMessageReplyMarkup):

```javascript
      if (cbData.indexOf("approve_") === 0 && currentInfo && String(currentInfo.parentChatId || "") !== String(chatId) && !verifyLinkChat_(chatId, 'ولي الأمر')) {
        sendTelegramMessage(chatId, '⚠️ ما قدرناش نتأكد إن رسائل البوت بتوصل لتيليجرامك، فالموافقة ما اتحفظتش. اتأكد إنك مش حاظر البوت واضغط «أوافق» تاني.');
        return ContentService.createTextOutput("OK");
      }
```

## الخطوة ٦ — check_bot_identity + verify_link_chat

ابحثي عن السطر ده:

```javascript
    if (data.action === "register_teacher") {
```

والصقي قبله على طول:

```javascript
    if (data.action === "check_bot_identity") {
      var meRes = UrlFetchApp.fetch("https://api.telegram.org/bot" + TELEGRAM_TOKEN + "/getMe", { muteHttpExceptions: true });
      var me = {};
      try { me = JSON.parse(meRes.getContentText()); } catch (eMe) {}
      var meR = (me && me.ok && me.result) ? me.result : {};
      var nonce = String(data.nonce || "");
      var digest = Utilities.computeDigest(Utilities.DigestAlgorithm.SHA_256, TELEGRAM_TOKEN + ":" + nonce, Utilities.Charset.UTF_8);
      var fp = digest.map(function (b) { var v = (b + 256) % 256; return ("0" + v.toString(16)).slice(-2); }).join("");
      return ContentService.createTextOutput(JSON.stringify({ ok: true, botId: meR.id ? String(meR.id) : "", botUsername: meR.username || "", tokenFingerprint: fp })).setMimeType(ContentService.MimeType.JSON);
    }
    if (data.action === "verify_link_chat") {
      var vRole = String(data.role || "");
      var vChat = String(data.chatId || "");
      if (!vChat && vRole === "teacher") {
        var tV = getTeacherInfo(ss);
        vChat = tV ? String(tV.chatId || "") : "";
      }
      if (!vChat && (vRole === "student" || vRole === "parent")) {
        var sV = findStudentByCode(ss, data.studentCode || data.code || "");
        vChat = sV ? String((vRole === "student" ? sV.studentChatId : sV.parentChatId) || "") : "";
      }
      if (!vChat) return ContentService.createTextOutput(JSON.stringify({ ok: true, delivered: false, status: "no_chat" })).setMimeType(ContentService.MimeType.JSON);
      var vLabel = vRole === "teacher" ? "المعلم المشرف" : vRole === "parent" ? "ولي الأمر" : "الطالب";
      var vText = String(data.text || ('🔎 رسالة تحقق من ربط أكاديمية ICT — بنتأكد إن تيليجرامك (' + vLabel + ') بيستقبل رسائل المنصة فعلًا قبل ما نعتمد الربط. لو وصلتك الرسالة دي يبقى الربط شغال ✅'));
      var vRes = sendTelegramMessage(vChat, vText);
      var vOk = tgDelivered_(vRes);
      return ContentService.createTextOutput(JSON.stringify({ ok: true, delivered: vOk, status: vOk ? "delivered" : "failed", messageId: vOk && vRes.result ? String(vRes.result.message_id || "") : "" })).setMimeType(ContentService.MimeType.JSON);
    }
```

## الخطوة ٧ — الشاتات في ردود الفحص (٣ استبدالات سطر بسطر)

٧أ. ابحثي عن:

```javascript
        chatId: teacher ? teacher.chatId : "",
```

واستبدليه بـ:

```javascript
        chatId: teacher ? teacher.chatId : "",
        teacherChat: teacher ? String(teacher.chatId || "") : "",
```

٧ب. ابحثي عن:

```javascript
  return ContentService.createTextOutput(JSON.stringify({ linked: linked, studentChat: sInfo ? String(sInfo.studentChatId || "") : "", ok: true })).setMimeType(ContentService.MimeType.JSON);
```

واستبدليه بـ:

```javascript
  return ContentService.createTextOutput(JSON.stringify({ linked: linked, studentChat: sInfo ? String(sInfo.studentChatId || "") : "", parentChat: sInfo ? String(sInfo.parentChatId || "") : "", ok: true })).setMimeType(ContentService.MimeType.JSON);
```

٧ج. ابحثي عن:

```javascript
      return ContentService.createTextOutput(JSON.stringify({ status: status, ok: true })).setMimeType(ContentService.MimeType.JSON);
```

واستبدليه بـ:

```javascript
      return ContentService.createTextOutput(JSON.stringify({ status: status, parentChat: info ? String(info.parentChatId || "") : "", studentChat: info ? String(info.studentChatId || "") : "", ok: true })).setMimeType(ContentService.MimeType.JSON);
```

## الخطوة ٨ — وقت القاهرة في log_activity

جوه جزء `if (data.action === "log_activity")` بس، استبدلي كل
`new Date()` بـ `cairoNow_(data.cairoTime)` — خمس مرات، في سطور
appendRow بتاعة سجل_الدخول وتقدم_الدروس ونتائج_الامتحانات
ودفتر_الأخطاء وخريطة_الإتقان. مثال أول سطر بعد الاستبدال:

```javascript
s.appendRow([cairoNow_(data.cairoTime), data.studentCode, nm, gradeTrack]);
```

## الخطوة ٩ — استبدال event و batch بالكامل

ابحثي عن `if (data.action === "event") {` وامسحي من السطر ده لحد
قبل السطر `if (data.action === "send_lesson_summary") {` على طول،
والصقي مكان اللي اتمسح:

```javascript
if (data.action === "event") {
  if (/تصفير|من الصفر|Zero State|fresh start/i.test(String(data.payload || ""))) {
    return ContentService.createTextOutput(JSON.stringify({ ok: true, stored: true })).setMimeType(ContentService.MimeType.JSON);
  }
  var sheetName = KIND_TO_SHEET[data.kind] || "سجل_الدخول";
  var sheet2 = ss.getSheetByName(sheetName) || ss.insertSheet(sheetName);
  var last = sheet2.getLastRow();
  if (last > 1) {
    var uuids = sheet2.getRange(2, 1, last - 1, 1).getValues();
    for (var r = 0; r < uuids.length; r++) {
      if (uuids[r][0] === data.uuid) {
        return ContentService.createTextOutput(JSON.stringify({ ok: true, duplicate: true })).setMimeType(ContentService.MimeType.JSON);
      }
    }
  }
  sheet2.appendRow([data.uuid, data.studentCode || "", cairoNow_(data.cairoTime), data.payload || ""]);
  return ContentService.createTextOutput(JSON.stringify({ ok: true, stored: true, sheet: sheetName })).setMimeType(ContentService.MimeType.JSON);
}
if (data.action === "batch") {
  var stored = 0;
  var added = 0;
  var corrected = 0;
  var uuidIndex = {};
  var allSheets = ss.getSheets();
  for (var siB = 0; siB < allSheets.length; siB++) {
    var shIdx = allSheets[siB];
    var lastIdx = shIdx.getLastRow();
    if (lastIdx < 2) continue;
    var valsIdx = shIdx.getRange(2, 1, lastIdx - 1, 3).getValues();
    for (var riB = 0; riB < valsIdx.length; riB++) {
      var uuidIdx = String(valsIdx[riB][0] || "");
      if (uuidIdx && !uuidIndex[uuidIdx]) {
        uuidIndex[uuidIdx] = { sheet: shIdx, row: riB + 2, time: valsIdx[riB][2] };
      }
    }
  }
  for (var i = 0; i < data.events.length; i++) {
    var ev = data.events[i];
    if (/تصفير|من الصفر|Zero State|fresh start/i.test(String(ev.payload || ""))) { stored++; continue; }
    var evUuid = String(ev.uuid || "");
    var hit = evUuid ? uuidIndex[evUuid] : null;
    if (hit) {
      var wantTime = cairoNow_(ev.cairoTime);
      var haveTime = hit.time instanceof Date
        ? Utilities.formatDate(hit.time, 'Africa/Cairo', 'yyyy-MM-dd HH:mm:ss')
        : String(hit.time || "");
      if (haveTime !== wantTime) {
        hit.sheet.getRange(hit.row, 3).setValue(wantTime);
        hit.time = wantTime;
        corrected++;
      }
      stored++;
      continue;
    }
    var name2 = KIND_TO_SHEET[ev.kind] || "سجل_الدخول";
    var sh = ss.getSheetByName(name2) || ss.insertSheet(name2);
    sh.appendRow([ev.uuid, ev.studentCode || "", cairoNow_(ev.cairoTime), ev.payload || ""]);
    if (evUuid) uuidIndex[evUuid] = { sheet: sh, row: sh.getLastRow(), time: cairoNow_(ev.cairoTime) };
    added++;
    stored++;
  }
  return ContentService.createTextOutput(JSON.stringify({ ok: true, stored: stored, added: added, corrected: corrected })).setMimeType(ContentService.MimeType.JSON);
}
```

## الخطوة ١٠ — fix_sheet_times

ابحثي عن السطر ده:

```javascript
    return ContentService.createTextOutput(JSON.stringify({ status: "unknown_action", ok: false })).setMimeType(ContentService.MimeType.JSON);
```

والصقي قبله على طول:

```javascript
if (data.action === "fix_sheet_times") {
  var timeTabs = [["سجل_الدخول", [1, 3]], ["تقدم_الدروس", [1, 3]], ["نتائج_الامتحانات", [1, 3]], ["دفتر_الأخطاء", [1, 3]], ["خريطة_الإتقان", [1, 3]], ["رسائل_أولياء_الأمور", [1, 3]], ["لوحة_المؤشرات", [3]], ["الواجبات", [1]], ["تسليم_الواجبات", [1]], ["التحديات", [1]], ["ملخصات_الدروس", [1]]];
  var fixedF = 0;
  for (var ti = 0; ti < timeTabs.length; ti++) {
    var shF = ss.getSheetByName(timeTabs[ti][0]);
    if (!shF) continue;
    var lastF = shF.getLastRow();
    if (lastF < 2) continue;
    for (var ci = 0; ci < timeTabs[ti][1].length; ci++) {
      var timeColF = timeTabs[ti][1][ci];
      var timesF = shF.getRange(2, timeColF, lastF - 1, 1).getValues();
      for (var fi = 0; fi < timesF.length; fi++) {
        var cellF = timesF[fi][0];
        if (cellF instanceof Date) {
          shF.getRange(fi + 2, timeColF).setValue(Utilities.formatDate(cellF, 'Africa/Cairo', 'yyyy-MM-dd HH:mm:ss'));
          fixedF++;
        }
      }
    }
  }
  return ContentService.createTextOutput(JSON.stringify({ ok: true, fixed: fixedF })).setMimeType(ContentService.MimeType.JSON);
}
```

ملحوظة: عمود ١ هو تاريخ صفوف log_activity عندك، وعمود ٣ هو وقت
صفوف event/batch — الاتنين بيتصححوا، والخلايا النصية ما بتتمسش.

## الخطوة ١١ — إصلاح صفوف الشيت واستكمال التبويبات الفاضية

دي الخطوة اللي بتصلّح اللي شفتيه: صفوف UUID تحت ترويسة التاريخ في
سجل_الدخول، وتسليم_الواجبات وخريطة_الإتقان ودفتر_الأخطاء وتقدم_الدروس
الفاضيين. المنصة هتبعت سجلات منظمة بأعمدة ترويساتك الحقيقية،
والمعالج ده بيحذف الصفوف القديمة في غير مكانها، وبيعرف على الموجود
أصلًا من غير تكرار (مفتاح مرجع في عمود مخفي بعد آخر ترويسة)،
وبيضيف الناقص بس، وبيرجع عدّ كل تبويب للمنصة للتأكيد.
(الإشعار اللي في الجنب «Analyse this data» ده اقتراح من Google Sheets
نفسه، مش من المنصة، وبيتقفل من الـ X بتاعته.)

ابحثي بـ Ctrl+F عن `record_batch_v2` — لو موجودة متلصقيش تاني.
لو مش موجودة، ابحثي عن السطر ده:

```javascript
    return ContentService.createTextOutput(JSON.stringify({ status: "unknown_action", ok: false })).setMimeType(ContentService.MimeType.JSON);
```

والصقي قبله على طول:

```javascript
// إصلاح سجلات الشيت (Mai, 2026-12-16): سجلات منظمة بأعمدة
// الترويسات الحقيقية لكل تبويب + حذف الصفوف القديمة اللي اتكتبت
// UUID تحت ترويسة التاريخ + منع تكرار بمفتاح مرجع في عمود مخفي.
function sheetCellText_(v) {
  if (v instanceof Date) return Utilities.formatDate(v, 'Africa/Cairo', 'yyyy-MM-dd HH:mm:ss');
  return String(v === undefined || v === null ? '' : v).trim();
}
function sheetCounts_(ss, headersMap) {
  var counts = {};
  for (var tab in headersMap) {
    var sh = ss.getSheetByName(tab);
    counts[tab] = sh ? Math.max(0, sh.getLastRow() - 1) : 0;
  }
  return counts;
}
if (data.action === "sheet_counts") {
  var tabsC = data.tabs || [];
  var headersC = {};
  for (var tc = 0; tc < tabsC.length; tc++) headersC[tabsC[tc]] = [];
  return ContentService.createTextOutput(JSON.stringify({ ok: true, counts: sheetCounts_(ss, headersC) })).setMimeType(ContentService.MimeType.JSON);
}
if (data.action === "record_batch_v2") {
  var headersMap = data.headers || {};
  var records = data.records || [];
  var repairUuids = {};
  var ru = data.repairUuids || [];
  for (var ui = 0; ui < ru.length; ui++) repairUuids[String(ru[ui])] = true;
  var deletedMisplaced = 0;
  if (ru.length) {
    var allSh = ss.getSheets();
    for (var si2 = 0; si2 < allSh.length; si2++) {
      var shD = allSh[si2];
      var lastD = shD.getLastRow();
      if (lastD < 2) continue;
      var colA = shD.getRange(2, 1, lastD - 1, 1).getValues();
      for (var ri2 = colA.length - 1; ri2 >= 0; ri2--) {
        if (repairUuids[sheetCellText_(colA[ri2][0])]) { shD.deleteRow(ri2 + 2); deletedMisplaced++; }
      }
    }
  }
  var dedupeTabs = { 'دفتر_الأخطاء': true, 'خريطة_الإتقان': true, 'تسليم_الواجبات': true, 'تقدم_الدروس': true };
  var deduped = 0;
  for (var dtab in dedupeTabs) {
    var shX = ss.getSheetByName(dtab);
    var hdrsX = headersMap[dtab] || [];
    if (!shX || !hdrsX.length || shX.getLastRow() < 3) continue;
    var valsX = shX.getRange(2, 1, shX.getLastRow() - 1, hdrsX.length).getValues();
    var seenX = {};
    for (var xi = valsX.length - 1; xi >= 0; xi--) {
      var sigX = valsX[xi].map(sheetCellText_).join('\u0001');
      if (seenX[sigX]) { shX.deleteRow(xi + 2); deduped++; } else { seenX[sigX] = true; }
    }
  }
  var added = 0, adopted = 0, skipped = 0;
  var indexByTab = {};
  function tabIndex_(tab) {
    if (indexByTab[tab]) return indexByTab[tab];
    var hdrs = headersMap[tab] || [];
    var sh = ss.getSheetByName(tab) || ss.insertSheet(tab);
    if (sh.getLastRow() === 0 && hdrs.length) sh.appendRow(hdrs.concat(['مرجع']));
    var refCol = hdrs.length + 1;
    try { sh.hideColumns(refCol); } catch (eHide) {}
    var keys = {}, sigs = {};
    var last = sh.getLastRow();
    if (last > 1) {
      var vals = sh.getRange(2, 1, last - 1, refCol).getValues();
      for (var i = 0; i < vals.length; i++) {
        var k = sheetCellText_(vals[i][refCol - 1]);
        if (k) keys[k] = i + 2;
        var sig = vals[i].slice(0, hdrs.length).map(sheetCellText_).join('\u0001');
        if (!sigs[sig]) sigs[sig] = i + 2;
      }
    }
    indexByTab[tab] = { sh: sh, hdrs: hdrs, refCol: refCol, keys: keys, sigs: sigs };
    return indexByTab[tab];
  }
  for (var r = 0; r < records.length; r++) {
    var rec = records[r];
    if (/تصفير|من الصفر|Zero State|fresh start/i.test((rec.cells || []).join(' '))) { skipped++; continue; }
    var ix = tabIndex_(rec.tab);
    if (ix.keys[rec.key]) { skipped++; continue; }
    var cells = (rec.cells || []).slice(0, ix.hdrs.length);
    while (cells.length < ix.hdrs.length) cells.push('');
    var sigR = cells.map(sheetCellText_).join('\u0001');
    if (ix.sigs[sigR]) {
      ix.sh.getRange(ix.sigs[sigR], ix.refCol).setValue(rec.key);
      ix.keys[rec.key] = ix.sigs[sigR];
      adopted++;
      continue;
    }
    ix.sh.appendRow(cells.concat([rec.key]));
    var newRow = ix.sh.getLastRow();
    ix.keys[rec.key] = newRow;
    ix.sigs[sigR] = newRow;
    added++;
  }
  return ContentService.createTextOutput(JSON.stringify({
    ok: true, added: added, adopted: adopted, skipped: skipped,
    deletedMisplaced: deletedMisplaced, deduped: deduped,
    counts: sheetCounts_(ss, headersMap)
  })).setMimeType(ContentService.MimeType.JSON);
}
```

وبعدين Publish ← New version على نفس الـ deployment بس —
من غير setupPolling ومن غير setupTelegramWebhook. أول ما تنشري
قولي «نشرت» والمنصة هتشغّل الإصلاح والاستكمال لوحدها وتأكد
بعدّ كل تبويب.

## الخطوة ١٢ — إصلاح التواريخ والأوقات اللي لسه مكتوبة غلط

دي عشان اللي قلتيه: «في تاريخ ووقت لسا مش مكتوبين صح مش كلهم
عدد قليل منهم». المعالج القديم كان بيحوّل خلايا التاريخ في
تبويبات معينة بس، ففضلت خلايا في «الطلاب» و«المعلم_المشرف»
وخلايا مكتوبة كنص بصيغة غلط. الخطوة دي بتمسح كل التبويبات
وأي عمود ترويسته فيها «تاريخ» أو «وقت»، وبتحوّل اللي لحظته
الحقيقية معروفة لصيغة القاهرة الموحدة، واللي مش معروف وقته
(تاريخ من غير وقت مثلًا) بيفضل زي ما هو وبيتبلّغ عنه بمكانه —
مفيش وقت هيُخترع. ٣ أجزاء صغيرة:

### ١٢أ — الصقي بعد دالة cairoNow_ على طول

ابحثي عن:

```javascript
function cairoNow_(provided) {
  if (provided) return String(provided);
  return Utilities.formatDate(new Date(), 'Africa/Cairo', 'yyyy-MM-dd HH:mm:ss');
}
```

والصقي بعده على طول:

```javascript
function cairoOffsetMs_(ms) {
  var z = Utilities.formatDate(new Date(ms), 'Africa/Cairo', 'Z'); // +0200 / +0300
  var sign = z.charAt(0) === '-' ? -1 : 1;
  var hh = Number(z.substring(1, 3)) || 0;
  var mm = Number(z.substring(3, 5)) || 0;
  return sign * (hh * 60 + mm) * 60000;
}
// قراءة خلية وقت من الشيت كلحظة حقيقية (epoch ms): خلية Date
// لحظتها دقيقة، والنص الموحد yyyy-MM-dd HH:mm:ss وقت قاهرة
// محلي — بنحسب إزاحة القاهرة في اللحظة دي نفسها (صيفي/شتوي)
// بدل Date.parse اللي بيقرأه بتوقيت مشروع الاسكريبت فيغلط.
function parseSheetTime_(v) {
  if (v instanceof Date) return isNaN(v.getTime()) ? 0 : v.getTime();
  if (typeof v === 'number') {
    if (v >= 1600000000000 && v <= 2000000000000) return v;
    if (v >= 1600000000 && v <= 2000000000) return v * 1000;
    return 0;
  }
  var s = String(v === undefined || v === null ? '' : v).trim();
  var m = s.match(/^(\d{4})-(\d{2})-(\d{2})[ T](\d{2}):(\d{2})(?::(\d{2}))?$/);
  if (m) {
    var guess = Date.UTC(Number(m[1]), Number(m[2]) - 1, Number(m[3]), Number(m[4]), Number(m[5]), Number(m[6] || 0));
    var epoch = guess - cairoOffsetMs_(guess);
    var off2 = cairoOffsetMs_(epoch);
    if (off2 !== cairoOffsetMs_(guess)) epoch = guess - off2;
    return epoch;
  }
  var p = Date.parse(s);
  return isNaN(p) ? 0 : p;
}
```

### ١٢ب — الصقي قبل سطر unknown_action

ابحثي عن السطر ده:

```javascript
    return ContentService.createTextOutput(JSON.stringify({ status: "unknown_action", ok: false })).setMimeType(ContentService.MimeType.JSON);
```

والصقي قبله على طول:

```javascript
// إصلاح كل خلايا التاريخ والوقت اللي لسه مكتوبة غلط (Mai,
// 2026-12-16 — «في تاريخ ووقت لسا مش مكتوبين صح مش كلهم عدد
// قليل منهم»): المعالج القديم fix_sheet_times كان بيحوّل خلايا
// Date بس وفي تبويبات معينة، ففضلت خلايا في «الطلاب» (تاريخ
// التسجيل) و«المعلم_المشرف» (تاريخ التفعيل) وخلايا نصية بصيغ
// غلط (ISO بـ Z يعني UTC، أو من غير ثواني، أو أرقام عربية، أو
// epoch). القاعدة الصارمة: مفيش وقت بيُخترع أبدًا — اللي لحظته
// الحقيقية قابلة للاسترجاع بيتحوّل لصيغة القاهرة الموحدة
// yyyy-MM-dd HH:mm:ss، واللي مش قابل (تاريخ من غير وقت، أو
// يوم/شهر ملتبسين الاتنين ≤ ١٢، أو نص مش تاريخ أصلًا) بيفضل
// زي ما هو وبيتبلّغ عنه بالتبويب والصف والقيمة عشان يتشاف.
function cairoTextOfMs_(ms) {
  return Utilities.formatDate(new Date(ms), 'Africa/Cairo', 'yyyy-MM-dd HH:mm:ss');
}
function pad2_(n) { return (n < 10 ? '0' : '') + n; }
function validYmdHms_(y, mo, d, h, mi, s) {
  if (y < 2020 || y > 2100 || mo < 1 || mo > 12 || d < 1 || d > 31 || h > 23 || mi > 59 || s > 59) return false;
  var dt = new Date(Date.UTC(y, mo - 1, d, h, mi, s));
  return dt.getUTCFullYear() === y && dt.getUTCMonth() === mo - 1 && dt.getUTCDate() === d;
}
function ymdHmsText_(y, mo, d, h, mi, s) {
  return y + '-' + pad2_(mo) + '-' + pad2_(d) + ' ' + pad2_(h) + ':' + pad2_(mi) + ':' + pad2_(s);
}
// تصنيف خلية واحدة: ok (سليمة) / fix (تتحوّل بقيمة value) /
// empty / unfixable (بتفضل زي ما هي، reason بيقول ليه).
function normalizeSheetTime_(v, allowDateOnly) {
  if (v === undefined || v === null || v === '') return { status: 'empty' };
  if (v instanceof Date) {
    if (isNaN(v.getTime())) return { status: 'unfixable', reason: 'خلية تاريخ تالفة' };
    return { status: 'fix', value: cairoTextOfMs_(v.getTime()), reason: 'خلية Date اتكتبت نصًا بتوقيت القاهرة' };
  }
  if (typeof v === 'number') {
    if (v >= 1600000000000 && v <= 2000000000000) return { status: 'fix', value: cairoTextOfMs_(v), reason: 'رقم epoch بالملي ثانية' };
    if (v >= 1600000000 && v <= 2000000000) return { status: 'fix', value: cairoTextOfMs_(v * 1000), reason: 'رقم epoch بالثواني' };
    if (v >= 30000 && v <= 70000) {
      // رقم تسلسلي بتاع Sheets: بيمثل وقت الحائط المعروض نفسه،
      // فبنفك مكوّناته زي ما هي من غير إزاحة منطقة زمنية.
      var days = Math.floor(v);
      var frac = v - days;
      var base = new Date(Date.UTC(1899, 11, 30) + days * 86400000);
      var secs = Math.round(frac * 86400);
      if (secs === 0 && !allowDateOnly) return { status: 'unfixable', reason: 'تاريخ من غير وقت — الوقت مش معروف ومش هيُخترع' };
      var y = base.getUTCFullYear(), mo = base.getUTCMonth() + 1, d = base.getUTCDate();
      if (allowDateOnly && secs === 0) return { status: 'fix', value: y + '-' + pad2_(mo) + '-' + pad2_(d), reason: 'رقم تسلسلي اتكتب تاريخًا' };
      return { status: 'fix', value: ymdHmsText_(y, mo, d, Math.floor(secs / 3600), Math.floor(secs % 3600 / 60), secs % 60), reason: 'رقم تسلسلي بتاع Sheets' };
    }
    return { status: 'unfixable', reason: 'رقم مش تاريخ معروف' };
  }
  var s = String(v).trim()
    .replace(/[٠-٩]/g, function (c) { return String('٠١٢٣٤٥٦٧٨٩'.indexOf(c)); })
    .replace(/[۰-۹]/g, function (c) { return String('۰۱۲۳۴۵۶۷۸۹'.indexOf(c)); });
  if (!s) return { status: 'empty' };
  var m = s.match(/^(\d{4})-(\d{2})-(\d{2}) (\d{2}):(\d{2}):(\d{2})$/);
  if (m) {
    return validYmdHms_(+m[1], +m[2], +m[3], +m[4], +m[5], +m[6])
      ? { status: 'ok' }
      : { status: 'unfixable', reason: 'تاريخ مستحيل (يوم أو شهر أو ساعة بره النطاق)' };
  }
  m = s.match(/^(\d{4})-(\d{2})-(\d{2})[T ](\d{2}):(\d{2})(?::(\d{2})(?:\.\d+)?)?\s*(Z|[+-]\d{2}:?\d{2})?$/i);
  if (m) {
    var yy = +m[1], mm2 = +m[2], dd = +m[3], hh = +m[4], mi = +m[5], sec = +(m[6] || 0);
    if (!validYmdHms_(yy, mm2, dd, hh, mi, sec)) return { status: 'unfixable', reason: 'تاريخ مستحيل (يوم أو شهر أو ساعة بره النطاق)' };
    if (m[7]) {
      var isoMs = Date.parse(s.replace(' ', 'T'));
      if (isNaN(isoMs)) return { status: 'unfixable', reason: 'صيغة ISO مش مقروءة' };
      return { status: 'fix', value: cairoTextOfMs_(isoMs), reason: 'وقت ISO بمنطقة زمنية اتحوّل للقاهرة' };
    }
    return { status: 'fix', value: ymdHmsText_(yy, mm2, dd, hh, mi, sec), reason: m[6] ? 'توحيد الصيغة' : 'ثواني ناقصة اتكملت :00' };
  }
  m = s.match(/^(\d{4})\/(\d{1,2})\/(\d{1,2})(?:[ ](\d{1,2}):(\d{2})(?::(\d{2}))?)?$/);
  if (m) {
    if (m[4] === undefined) {
      if (allowDateOnly && validYmdHms_(+m[1], +m[2], +m[3], 0, 0, 0)) return { status: 'fix', value: m[1] + '-' + pad2_(+m[2]) + '-' + pad2_(+m[3]), reason: 'توحيد صيغة التاريخ' };
      return { status: 'unfixable', reason: 'تاريخ من غير وقت — الوقت مش معروف ومش هيُخترع' };
    }
    if (!validYmdHms_(+m[1], +m[2], +m[3], +m[4], +m[5], +(m[6] || 0))) return { status: 'unfixable', reason: 'تاريخ مستحيل (يوم أو شهر أو ساعة بره النطاق)' };
    return { status: 'fix', value: ymdHmsText_(+m[1], +m[2], +m[3], +m[4], +m[5], +(m[6] || 0)), reason: 'توحيد الصيغة' };
  }
  m = s.match(/^(\d{1,2})[\/\-](\d{1,2})[\/\-](\d{4})(?:[ ](\d{1,2}):(\d{2})(?::(\d{2}))?\s*(AM|PM|ص|م)?)?$/i);
  if (m) {
    var a = +m[1], b = +m[2], yr = +m[3];
    var day, mon;
    if (a > 12 && b <= 12) { day = a; mon = b; }
    else if (b > 12 && a <= 12) { mon = a; day = b; }
    else return { status: 'unfixable', reason: 'يوم وشهر ملتبسين (الاتنين ≤ ١٢) — مش هنخمّن' };
    if (m[4] === undefined) {
      if (allowDateOnly && validYmdHms_(yr, mon, day, 0, 0, 0)) return { status: 'fix', value: yr + '-' + pad2_(mon) + '-' + pad2_(day), reason: 'توحيد صيغة التاريخ' };
      return { status: 'unfixable', reason: 'تاريخ من غير وقت — الوقت مش معروف ومش هيُخترع' };
    }
    var hr = +m[4];
    var ampm = (m[7] || '').toUpperCase();
    if (ampm === 'PM' || ampm === 'م') { if (hr < 12) hr += 12; }
    if (ampm === 'AM' || ampm === 'ص') { if (hr === 12) hr = 0; }
    if (!validYmdHms_(yr, mon, day, hr, +m[5], +(m[6] || 0))) return { status: 'unfixable', reason: 'تاريخ مستحيل (يوم أو شهر أو ساعة بره النطاق)' };
    return { status: 'fix', value: ymdHmsText_(yr, mon, day, hr, +m[5], +(m[6] || 0)), reason: 'صيغة يوم/شهر/سنة اتوحدت' };
  }
  if (/^\d{13}$/.test(s)) return { status: 'fix', value: cairoTextOfMs_(Number(s)), reason: 'رقم epoch بالملي ثانية' };
  if (/^\d{10}$/.test(s)) return { status: 'fix', value: cairoTextOfMs_(Number(s) * 1000), reason: 'رقم epoch بالثواني' };
  m = s.match(/^(\d{4})-(\d{2})-(\d{2})$/);
  if (m) {
    if (!validYmdHms_(+m[1], +m[2], +m[3], 0, 0, 0)) return { status: 'unfixable', reason: 'تاريخ مستحيل (يوم أو شهر بره النطاق)' };
    if (allowDateOnly) return { status: 'ok' };
    return { status: 'unfixable', reason: 'تاريخ من غير وقت — الوقت مش معروف ومش هيُخترع' };
  }
  return { status: 'unfixable', reason: 'نص مش تاريخ معروف' };
}
// مسح كل تبويبات الشيت: أعمدة التاريخ المعروفة صراحةً + أي عمود
// ترويسته فيها «تاريخ» أو «وقت» في أي تبويب تاني + عمود الوقت
// القديم (٣) في صفوف event اللي أولها UUID. dryRun بيعدّ بس.
function fixSheetTimesScan_(ss, dryRun) {
  var known = {
    'سجل_الدخول': [1], 'تقدم_الدروس': [1], 'نتائج_الامتحانات': [1],
    'دفتر_الأخطاء': [1], 'خريطة_الإتقان': [1], 'رسائل_أولياء_الأمور': [1],
    'لوحة_المؤشرات': [1], 'الواجبات': [1, 8], 'تسليم_الواجبات': [1],
    'التحديات': [1], 'ملخصات_الدروس': [1], 'الطلاب': [13],
    'المعلم_المشرف': [5], 'Temp_Roles': [4]
  };
  var legacyCol3 = { 'سجل_الدخول': 1, 'تقدم_الدروس': 1, 'نتائج_الامتحانات': 1, 'دفتر_الأخطاء': 1, 'خريطة_الإتقان': 1, 'رسائل_أولياء_الأمور': 1, 'لوحة_المؤشرات': 1 };
  var uuidRe = /^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/i;
  var perTab = {};
  var totals = { fixed: 0, ok: 0, empty: 0, unfixable: 0 };
  var sheets = ss.getSheets();
  for (var si = 0; si < sheets.length; si++) {
    var sh = sheets[si];
    var tab = sh.getName();
    var lastRow = sh.getLastRow();
    var lastCol = sh.getLastColumn();
    if (lastRow < 2 || lastCol < 1) continue;
    var vals = sh.getRange(1, 1, lastRow, lastCol).getValues();
    var cols = {};
    var kc = known[tab] || [];
    for (var k = 0; k < kc.length; k++) if (kc[k] <= lastCol) cols[kc[k]] = true;
    for (var hc = 1; hc <= lastCol; hc++) {
      var header = String(vals[0][hc - 1] || '');
      if (header.indexOf('تاريخ') >= 0 || header.indexOf('وقت') >= 0) cols[hc] = true;
    }
    var colList = Object.keys(cols).map(Number);
    if (!colList.length && !legacyCol3[tab]) continue;
    var rep = { fixed: 0, ok: 0, empty: 0, unfixable: 0, samples: [] };
    var fixedSamples = 0;
    for (var r = 2; r <= lastRow; r++) {
      var rowVals = vals[r - 1];
      // صف event قديم أوله UUID: العمود الأول مرجع مش تاريخ،
      // والوقت الحقيقي في العمود التالت — فالأول ما يتفحصش.
      var legacyUuidRow = legacyCol3[tab] && uuidRe.test(String(rowVals[0] || '').trim());
      var checkCols = legacyUuidRow ? colList.filter(function (c) { return c !== 1; }) : colList.slice();
      if (legacyUuidRow && checkCols.indexOf(3) < 0) checkCols.push(3);
      for (var ci = 0; ci < checkCols.length; ci++) {
        var col = checkCols[ci];
        var cell = rowVals[col - 1];
        // عناوين مؤشرات اللوحة الأصلية في العمود الأول نصوص من
        // غير أرقام — مش خلايا تاريخ أصلًا فما تتعدش غير قابلة.
        if (tab === 'لوحة_المؤشرات' && col === 1 && typeof cell === 'string' && !/[0-9٠-٩۰-۹]/.test(cell)) continue;
        var allowDateOnly = tab === 'الواجبات' && col === 8;
        var res = normalizeSheetTime_(cell, allowDateOnly);
        if (res.status === 'fix') {
          rep.fixed++; totals.fixed++;
          // فرض صيغة النص قبل الكتابة: من غيرها Sheets بيحوّل
          // النص الشبيه بالتاريخ لخلية Date تاني بنفس تنسيقها
          // القديم، فالإصلاح ما يثبتش ولا يظهر موحدًا.
          if (!dryRun) { var timeCell = sh.getRange(r, col); timeCell.setNumberFormat('@'); timeCell.setValue(res.value); }
          if (fixedSamples < 5) { fixedSamples++; rep.samples.push({ row: r, col: col, from: String(cell instanceof Date ? cairoTextOfMs_(cell.getTime()) + ' (خلية Date)' : cell).slice(0, 40), to: res.value, reason: res.reason }); }
        } else if (res.status === 'ok') { rep.ok++; totals.ok++; }
        else if (res.status === 'empty') { rep.empty++; totals.empty++; }
        else {
          rep.unfixable++; totals.unfixable++;
          if (rep.samples.length < 60) rep.samples.push({ row: r, col: col, from: String(cell).slice(0, 40), to: '', reason: res.reason });
        }
      }
    }
    if (rep.fixed || rep.unfixable || rep.ok) perTab[tab] = rep;
  }
  return { dryRun: !!dryRun, fixed: totals.fixed, ok: totals.ok, empty: totals.empty, unfixable: totals.unfixable, perTab: perTab };
}
if (data.action === "fix_sheet_times_v2") {
  var repT = fixSheetTimesScan_(ss, data.dryRun === true);
  repT.ok = true;
  return ContentService.createTextOutput(JSON.stringify(repT)).setMimeType(ContentService.MimeType.JSON);
}
```

### ١٢ج — سطرين يتعدّلوا (عشان وقت رسائل أولياء الأمور يفضل مظبوط بعد التحويل)

ابحثي عن السطر ده:

```javascript
      else if (d) { const p = Date.parse(d); if (p) t = p; }
```

وخليه:

```javascript
      else if (d) { const p = parseSheetTime_(d); if (p) t = p; }
```

وابحثي عن السطر ده:

```javascript
      const d = rows[i][0] instanceof Date ? rows[i][0].getTime() : Date.parse(rows[i][0]);
```

وخليه:

```javascript
      const d = parseSheetTime_(rows[i][0]);
```

وبعدين Publish ← New version على نفس الـ deployment بس —
من غير setupPolling ومن غير setupTelegramWebhook. أول ما تنشري
قولي «نشرت» والمنصة هتشغّل الإصلاح لوحدها وتقولك اتصلّح كام
في كل تبويب، وأي خلية مش قابلة للإصلاح هتتقال بمكانها وقيمتها.

## الخطوة ١٣ — تثبيت إصلاح الأوقات (بعد نشر خطوة ١٢ وتشغيلها حيًّا)

التشغيل الحي بعد نشر خطوة ١٢ أعاد كتابة ١٥٣ خلية، لكن إعادة
المسح لقتها كلها خلايا Date تاني (السليم = ٠): Sheets بيحوّل
النص الشبيه بالتاريخ لتاريخ من جديد بتنسيق الخلية القديم،
فالإصلاح ما ثبتش. وكمان اتعدّت ١٥ خلية «مش قابلة للإصلاح»
وهي مش تواريخ أصلًا (٧ عناوين مؤشرات في لوحة_المؤشرات، و٧
صفوف UUID قديمة في سجل_الدخول وقتها الحقيقي في العمود التالت،
و«خلال 3 أيام» في الواجبات). التعديلات دي في دالة
`fixSheetTimesScan_` بس — ابحثي عن اسمها وعدّلي جواها:

١) ابحثي عن السطر ده:

```javascript
    var rep = { fixed: 0, ok: 0, empty: 0, unfixable: 0, samples: [] };
```

وخليه سطرين:

```javascript
    var rep = { fixed: 0, ok: 0, empty: 0, unfixable: 0, samples: [] };
    var fixedSamples = 0;
```

٢) ابحثي عن السطرين دول:

```javascript
      var checkCols = colList.slice();
      if (legacyCol3[tab] && uuidRe.test(String(rowVals[0] || '').trim()) && checkCols.indexOf(3) < 0) checkCols.push(3);
```

وخليهم:

```javascript
      var legacyUuidRow = legacyCol3[tab] && uuidRe.test(String(rowVals[0] || '').trim());
      var checkCols = legacyUuidRow ? colList.filter(function (c) { return c !== 1; }) : colList.slice();
      if (legacyUuidRow && checkCols.indexOf(3) < 0) checkCols.push(3);
```

٣) ابحثي عن السطر ده:

```javascript
        var allowDateOnly = tab === 'الواجبات' && col === 8;
```

وحطي قبله على طول السطر ده:

```javascript
        if (tab === 'لوحة_المؤشرات' && col === 1 && typeof cell === 'string' && !/[0-9٠-٩۰-۹]/.test(cell)) continue;
```

٤) ابحثي عن السطر ده (ده أهم سطر — هو اللي بيثبّت الإصلاح):

```javascript
          if (!dryRun) sh.getRange(r, col).setValue(res.value);
```

وخليه:

```javascript
          if (!dryRun) { var timeCell = sh.getRange(r, col); timeCell.setNumberFormat('@'); timeCell.setValue(res.value); }
```

٥) ابحثي عن السطر ده:

```javascript
          if (rep.samples.length < 5) rep.samples.push({ row: r, col: col, from: String(cell instanceof Date ? cairoTextOfMs_(cell.getTime()) + ' (خلية Date)' : cell).slice(0, 40), to: res.value, reason: res.reason });
```

وخليه:

```javascript
          if (fixedSamples < 5) { fixedSamples++; rep.samples.push({ row: r, col: col, from: String(cell instanceof Date ? cairoTextOfMs_(cell.getTime()) + ' (خلية Date)' : cell).slice(0, 40), to: res.value, reason: res.reason }); }
```

٦) ابحثي عن السطر ده:

```javascript
          if (rep.samples.length < 10) rep.samples.push({ row: r, col: col, from: String(cell).slice(0, 40), to: '', reason: res.reason });
```

وخليه:

```javascript
          if (rep.samples.length < 60) rep.samples.push({ row: r, col: col, from: String(cell).slice(0, 40), to: '', reason: res.reason });
```

وبعدين Publish ← New version على نفس الـ deployment بس —
من غير setupPolling ومن غير setupTelegramWebhook — وقولي
«نشرت» والمنصة هتشغّل الإصلاح وتعيد المسح للتأكد إن الخلايا
بقت نصوص سليمة (ok) ومش هتتكتب تاني.

## آخر خطوة

Deploy ← Manage deployments ← تعديل ← Version: New version ← Deploy.
من غير setupPolling ومن غير setupTelegramWebhook.
