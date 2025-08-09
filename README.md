function SimpleWebsite() {
  return (
    <div className="min-h-screen bg-gray-50 text-gray-900 font-sans">
      {/* Header */}
      <header className="bg-white shadow-sm">
        <div className="max-w-6xl mx-auto px-6 py-4 flex items-center justify-between">
          <div className="flex items-center gap-3">
            <div className="w-10 h-10 bg-indigo-600 rounded-full flex items-center justify-center text-white font-bold">م</div>
            <div>
              <h1 className="text-lg font-semibold">موقعي</h1>
              <p className="text-sm text-gray-500">حلول إلكترونية بسيطة</p>
            </div>
          </div>

          <nav className="hidden md:flex gap-6 items-center text-sm">
            <a href="#home" className="hover:text-indigo-600">الصفحة الرئيسية</a>
            <a href="#services" className="hover:text-indigo-600">خدمات</a>
            <a href="#about" className="hover:text-indigo-600">عنّا</a>
            <a href="#contact" className="px-4 py-2 bg-indigo-600 text-white rounded-md">تواصل</a>
          </nav>
        </div>
      </header>

      {/* Hero */}
      <section id="home" className="py-20">
        <div className="max-w-6xl mx-auto px-6 grid grid-cols-1 md:grid-cols-2 gap-8 items-center">
          <div>
            <h2 className="text-4xl font-extrabold mb-4 leading-tight">صمم حضورك الرقمي بسرعة واحتراف</h2>
            <p className="text-gray-600 mb-6">صفحة بسيطة، نظيفة، ومتجاوبة تعمل على جميع الأجهزة. مناسبة للأعمال الصغيرة، البورتفوليو، أو صفحات الهبوط.</p>
            <div className="flex gap-3">
              <a href="#contact" className="px-6 py-3 bg-indigo-600 text-white rounded-md font-semibold">ابداء الآن</a>
              <a href="#services" className="px-6 py-3 border rounded-md">عرض الميزات</a>
            </div>
          </div>

          <div className="bg-white rounded-2xl shadow-lg p-6">
            <div className="h-64 flex items-center justify-center border-2 border-dashed border-gray-200 rounded-lg">
              <p className="text-gray-400">مكان صورة أو نموذج عرض</p>
            </div>
            <ul className="mt-6 space-y-3 text-sm text-gray-700">
              <li>• استجابة كاملة (Responsive)</li>
              <li>• تحسين سرعة التحميل</li>
              <li>• تصميم بسيط وسهل التعديل</li>
            </ul>
          </div>
        </div>
      </section>

      {/* Services */}
      <section id="services" className="py-12 bg-white">
        <div className="max-w-6xl mx-auto px-6">
          <h3 className="text-2xl font-bold mb-6">خدماتنا</h3>
          <div className="grid grid-cols-1 md:grid-cols-3 gap-6">
            <div className="p-6 border rounded-lg">
              <h4 className="font-semibold mb-2">تصميم مواقع</h4>
              <p className="text-sm text-gray-600">تصميم صفحات واجهة مستخدم جذابة ومناسبة لهدفك.</p>
            </div>
            <div className="p-6 border rounded-lg">
              <h4 className="font-semibold mb-2">استضافة ورفع</h4>
              <p className="text-sm text-gray-600">نساعدك بنشر الموقع وإعداده على استضافة سريعة.</p>
            </div>
            <div className="p-6 border rounded-lg">
              <h4 className="font-semibold mb-2">تحسين SEO</h4>
              <p className="text-sm text-gray-600">نحن نجهز الموقع ليظهر بشكل أفضل في محركات البحث.</p>
            </div>
          </div>
        </div>
      </section>

      {/* About */}
      <section id="about" className="py-12">
        <div className="max-w-6xl mx-auto px-6 grid grid-cols-1 md:grid-cols-2 gap-8 items-center">
          <div>
            <h3 className="text-2xl font-bold mb-4">من نحن</h3>
            <p className="text-gray-600">فريق صغير متخصص في تصميم مواقع سريعة وبسيطة. نعمل مع عملاء محليين ونساعدهم على بناء حضور رقمي فعال.</p>
          </div>
          <div>
            <div className="p-6 bg-indigo-50 rounded-lg">
              <p>نسعى لتقديم أفضل الحلول التقنية بأعلى جودة وبتكلفة مناسبة.</p>
            </div>
          </div>
        </div>
      </section>

      {/* Contact */}
      <section id="contact" className="py-12 bg-white">
        <div className="max-w-4xl mx-auto px-6">
          <h3 className="text-2xl font-bold mb-6">تواصل معنا</h3>
          <form className="grid grid-cols-1 gap-6">
            <input
              type="text"
              placeholder="الاسم الكامل"
              className="border border-gray-300 rounded-md px-4 py-2 focus:outline-none focus:ring-2 focus:ring-indigo-600"
            />
            <input
              type="email"
              placeholder="البريد الإلكتروني"
              className="border border-gray-300 rounded-md px-4 py-2 focus:outline-none focus:ring-2 focus:ring-indigo-600"
            />
            <textarea
              placeholder="رسالتك"
              rows={5}
              className="border border-gray-300 rounded-md px-4 py-2 focus:outline-none focus:ring-2 focus:ring-indigo-600"
            ></textarea>
            <button
              type="submit"
              className="bg-indigo-600 text-white px-6 py-3 rounded-md font-semibold hover:bg-indigo-700 transition"
            >
              إرسال
            </button>
          </form>
        </div>
      </section>

      {/* Footer */}
      <footer className="bg-gray-100 py-6 mt-12">
        <div className="max-w-6xl mx-auto px-6 text-center text-gray-600 text-sm">
          جميع الحقوق محفوظة &copy; 2025
        </div>
      </footer>
    </div>
  );
}
