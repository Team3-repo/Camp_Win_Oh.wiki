你的 `handleReset` 函數定義看起來是正確的，不過在 `Button` 的 `onClick` 屬性中使用 `handleReset` 時，應該傳遞函數本身，而不是函數的調用結果。你目前的代碼中，`onClick={handleReset()}` 會立即調用 `handleReset` 函數，而不是在按鈕被點擊時調用它。正確的用法是 `onClick={handleReset}`。

這裡是修正過的 `Button` 設置：

```jsx
<Button label="儲存變更" onClick={handleReset} type="btn-reg" />
```

此外，還有一些細節需要注意：

1. **`id` 唯一性**：你在 `FormField` 組件中使用了重複的 `id` 值 `address`。這可能會引起問題，因為每個 `id` 應該在整個文檔中是唯一的。請為每個 `FormField` 使用唯一的 `id`。

2. **`handleReset` 函數**：`handleReset` 函數的作用是重置表單的狀態，所以在 `Button` 的 `onClick` 中只需要傳遞 `handleReset` 函數本身。

3. **`FormField` 組件**：你使用的 `FormField` 組件應該要能接受 `value` 和 `onChange` 屬性，以便可以正確地控制表單數據。如果 `FormField` 組件沒有這些屬性，你需要根據需要調整它。

更新後的代碼如下：

```jsx
import FormField from '@/components/form/FormField';
import React, { useState } from 'react';
import Button from '@/components/book/button';
import Navbar from '@/components/event/navbar';
import Footer1 from '@/components/event/footer1';
import styles from '@/styles/user/profile.module.css';
import customBody from '@/styles/user/customBody.module.css';
import Image from 'next/image';

export default function Profile() {
  const [formData, setFormData] = useState({
    name: '',
    email: '',
    address: '',
    birthDate: '',
  });

  const handleChange = (e) => {
    const { name, value } = e.target;
    setFormData({
      ...formData,
      [name]: value
    });
  };

  const handleReset = () => {
    setFormData({
      name: '',
      email: '',
      address: '',
      birthDate: ''
    });
  };

  const handleSubmit = (e) => {
    e.preventDefault();
    // 處理表單提交邏輯
    console.log('表單提交:', formData);
  };

  return (
    <div className={customBody.noGlobal}>
      <Navbar />
      <div className={styles.container}>
        <h1 className="nav">設定</h1>

        {/* 按鈕切換 */}
        <div className={styles.buttonGroup}>
          <Button label="個人資料" onClick={() => alert('Button clicked!')} />
          <Button
            label="付款方式"
            onClick={() => alert('Button clicked!')}
            type="btn-reg"
          />
          <Button
            label="安全性"
            onClick={() => alert('Button clicked!')}
            type="btn-reg"
          />
        </div>

        {/* 個人圖片 */}
        <section className={styles.outsideAvatar}>
          <div className={styles.avatarWrapper}>
            <Image
              src="/pics/avatar-1.png"
              alt="Avatar"
              width={500}
              height={500}
            />
          </div>
          <div>
            <h4>個人資料圖片</h4>
            <p>支援 3MB 以下的 png, jpeg, gif</p>
          </div>
        </section>

        <hr />

        <form onSubmit={handleSubmit}>
          <section className="basic-details">
            <h2>基本詳情</h2>
            <FormField
              label="姓名"
              id="name"
              name="name"
              type="text"
              placeholder="請輸入姓名"
              required={true}
              width="100%"
              value={formData.name}
              onChange={handleChange}
            />
            <FormField
              label="Email"
              id="email"
              name="email"
              type="email"
              placeholder="請輸入email"
              required={true}
              width="100%"
              value={formData.email}
              onChange={handleChange}
            />
            <FormField
              label="地址"
              id="address"
              name="address"
              type="text"
              placeholder="請輸入地址"
              required={true}
              width="100%"
              value={formData.address}
              onChange={handleChange}
            />
            <FormField
              label="生日"
              id="birthDate"
              name="birthDate"
              type="date"
              placeholder="請輸入生日"
              required={true}
              width="100%"
              value={formData.birthDate}
              onChange={handleChange}
            />
          </section>

          <section
            style={{
              display: 'flex',
              gap: '5px',
              justifyContent: 'flex-end',
              margin: '20px 0',
            }}
          >
            <Button label="取消" onClick={handleReset} />
            <Button label="儲存變更" type="btn-reg" />
          </section>
        </form>
      </div>

      <Footer1 />
    </div>
  );
}
```

在這個版本中：

- **`handleChange`** 函數用於處理輸入字段的變更。
- **`handleReset`** 用於重置表單數據。
- **`FormField`** 組件現在包括 `value` 和 `onChange` 屬性，以便能夠從 `formData` 更新它的值。