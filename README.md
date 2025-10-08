<!DOCTYPE html>
<html lang="fa">
<head>
  <meta charset="UTF-8">
  <title>سایت املاک تهران</title>
  <style>
    body { font-family: sans-serif; direction: rtl; background: #f9f9f9; margin: 0; padding: 0; }
    header { background: #007bff; color: white; padding: 1rem; display: flex; justify-content: space-between; align-items: center; }
    .container { padding: 1rem; }
    .hidden { display: none; }
    form, .ad { background: white; padding: 1rem; margin-top: 1rem; border-radius: 8px; box-shadow: 0 2px 5px rgba(0,0,0,0.1); }
    label { display: block; margin-top: 10px; }
    input, select, textarea { width: 100%; padding: 0.5rem; margin-top: 4px; }
    button { padding: 0.5rem 1rem; margin-top: 10px; cursor: pointer; }
  </style>
</head>
<body>
  <header>
    <h1>سایت املاک تهران</h1>
    <button onclick="toggleForm()">ثبت آگهی</button>
  </header>

  <div class="container">
    <div id="formDiv" class="hidden">
      <form id="adForm">
        <label>نام و نام خانوادگی:
          <input type="text" name="fullname" required>
        </label>
        <label>عنوان:
          <input type="text" name="title" required>
        </label>
        <label>توضیحات:
          <textarea name="description" required></textarea>
        </label>
        <label>شماره تماس:
          <input type="tel" name="phone" required>
        </label>
        <label>نوع آگهی:
          <select name="type">
            <option value="رایگان">رایگان (یک هفته)</option>
            <option value="ویژه">ویژه (یک ماه - 50000 تومان)</option>
          </select>
        </label>
        <label>تمام مناطق استان تهران:
          <select name="region">
            <option>منطقه 1</option>
            <option>منطقه 2</option>
            <option>منطقه 3</option>
            <option>منطقه 4</option>
            <option>منطقه 5</option>
            <option>منطقه 6</option>
            <option>منطقه 7</option>
            <option>منطقه 8</option>
            <option>منطقه 9</option>
            <option>منطقه 10</option>
            <option>منطقه 11</option>
            <option>منطقه 12</option>
            <option>منطقه 13</option>
            <option>منطقه 14</option>
            <option>منطقه 15</option>
            <option>منطقه 16</option>
            <option>منطقه 17</option>
            <option>منطقه 18</option>
            <option>منطقه 19</option>
            <option>منطقه 20</option>
            <option>منطقه 21</option>
            <option>منطقه 22</option>
            <option>اسلام‌شهر</option>
            <option>رباط‌کریم</option>
            <option>پاکدشت</option>
            <option>پردیس</option>
            <option>ورامین</option>
            <option>بهارستان</option>
            <option>قرچک</option>
            <option>دماوند</option>
            <option>ملارد</option>
            <option>شهریار</option>
            <option>ری</option>
            <option>سایر</option>
          </select>
        </label>
        <label>تصاویر (حداکثر 5 عدد):
          <input type="file" name="images" accept="image/*" multiple required>
        </label>
        <p>برای آگهی ویژه مبلغ ۵۰,۰۰۰ تومان به کارت پارسیان: <strong>6221061105204483</strong> به نام حسین مصطفی نژاد واریز کنید.</p>
        <button type="submit">ارسال آگهی</button>
      </form>
    </div>

    <div>
      
      <label>نوع ملک:
        <select>
          <option>همه</option>
          <option>آپارتمان</option>
          <option>ویلایی</option>
          <option>زمین</option>
          <option>مغازه</option>
          <option>دفتر کار</option>
        </select>
      </label>
      <label>حداقل متراژ:
        <input type="number" placeholder="مثلاً 50 متر">
      </label>
      <label>حداکثر متراژ:
        <input type="number" placeholder="مثلاً 150 متر">
      </label>
      <label>تعداد خواب:
        <select>
          <option>همه</option>
          <option>1 خواب</option>
          <option>2 خواب</option>
          <option>3 خواب</option>
          <option>4 خواب یا بیشتر</option>
        </select>
      </label>
      </label>
      <label>قیمت:
        <input type="number" placeholder="حداکثر قیمت (تومان)">
      </label>
      <button>جستجو</button>
    </div>

    <h2>نمونه آگهی‌ها</h2>
    <div class="ad">
      <h3>آپارتمان 80 متری در منطقه 2</h3>
      <p>نام: علی احمدی</p>
      <p>توضیحات: طبقه دوم، نوساز، نزدیک مترو</p>
      <p>شماره تماس: 09120000000</p>
    </div>
    <div class="ad">
      <h3>فروش خانه ویلایی در منطقه 1</h3>
      <p>نام: سارا محمدی</p>
      <p>توضیحات: با حیاط بزرگ و پارکینگ</p>
      <p>شماره تماس: 09121234567</p>
    </div>
    <div class="ad">
      <h3>رهن کامل واحد 120 متری</h3>
      <p>نام: محسن کریمی</p>
      <p>توضیحات: بدون واسطه، طبقه سوم</p>
      <p>شماره تماس: 09350001122</p>
    </div>
    <div class="ad">
      <h3>فروش زمین در منطقه 4</h3>
      <p>نام: لیلا فراهانی</p>
      <p>توضیحات: مناسب ساخت و ساز</p>
      <p>شماره تماس: 09191111111</p>
    </div>
    <div class="ad">
      <h3>اجاره سوئیت دانشجویی</h3>
      <p>نام: حسن ابراهیمی</p>
      <p>توضیحات: مناسب افراد مجرد، دارای کولر و گاز</p>
      <p>شماره تماس: 09180009999</p>
    </div>
  </div>

  <script>
    function toggleForm() {
      const formDiv = document.getElementById('formDiv');
      formDiv.classList.toggle('hidden');
    }
      const searchBtn = document.querySelector('button');
    searchBtn.addEventListener('click', function () {
      const filters = document.querySelectorAll('div.container select, div.container input');
      const ads = document.querySelectorAll('.ad');
      ads.forEach(ad => ad.style.display = 'block');

      filters.forEach(filter => {
        const value = filter.value.trim();
        if (value && value !== 'همه') {
          ads.forEach(ad => {
            if (!ad.innerText.includes(value)) {
              ad.style.display = 'none';
            }
          });
        }
      });
    });
      const inputs = document.querySelectorAll('div.container select, div.container input');
    inputs.forEach(input => {
      input.addEventListener('input', () => {
        const ads = document.querySelectorAll('.ad');
        ads.forEach(ad => ad.style.display = 'block');

        inputs.forEach(filter => {
          const value = filter.value.trim();
          if (value && value !== 'همه') {
            ads.forEach(ad => {
              if (!ad.innerText.includes(value)) {
                ad.style.display = 'none';
              }
            });
          }
        });
      });
    });
  </script>
</body>
</html>
