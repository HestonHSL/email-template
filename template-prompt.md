好的，我来总结这个邮件模板项目的Prompt和UI规则。

## ProtoTi 邮件模板设计规范

### 一、通用UI规则

#### 1. 颜色规范
- **主色调**
  - 蓝色（按钮/Footer）：`#0060fe`
  - 绿色（标题/步骤）：`#38761d`
  - 黑色（主标题）：`#000000`
  - 灰色（正文）：`#878787` 或 `#333333`
  - 链接蓝：`#3b7ddd`
  - 分割线：`#d4d4d4` 或 `#cccccc`

#### 2. 字号规范（桌面端）
- Logo高度：`70px`
- 主标题（Title）：`40px`，粗体
- 副标题：`20px` - `28px`
- 订单号：`18px`，绿色
- 正文：`18px`（欢迎类）或 `12px`（详情类）
- 按钮：`18px`
- Footer：`12px`
- 产品详情：`12px` - `14px`

#### 3. 字号规范（手机端）
- Logo高度：`50px`
- 主标题：`32px`
- 正文：`14px` - `18px`
- 按钮：`16px`
- Footer：`11px`

#### 4. 间距规范
- Container padding：`30px 20px 0 20px`（桌面）/ `20px 15px 0 15px`（手机）
- 元素间距：`15px` - `20px`
- 按钮padding：`5px 30px`
- Divider margin：`20px 0`

#### 5. 布局规范
- 最大宽度：`700px`
- 背景色：`#f5f5f5`
- 容器背景：`#ffffff`
- Container底部padding为0，让蓝色Footer无缝衔接
- Footer使用负margin（`-20px`）延伸到容器边缘

---

### 二、响应式规则（手机端 ≤600px）

#### 1. 多列布局转单列
- **3列表格** → 垂直排列
- **2列地址** → 垂直排列
- **3步骤** → 垂直排列
- **产品信息** → 垂直排列

#### 2. 产品展示规则（订单类模板）
- 图片/产品信息盒子：宽度 `60%`，居中
- 图片和数量：居中对齐
- 产品详情：盒子居中，文字左对齐
- 备注：左对齐

#### 3. 订单总计（Summary）
- 手机端改为垂直布局
- 整体靠右对齐（`align-items: flex-end`）

---

### 三、模板类型及特点

#### 1. **template-confirmation.html** - 订单确认
- 包含产品列表（图片+详情+价格）
- 订单总计信息（两列：label + value）
- 地址信息（Shipping & Billing）
- 3步骤进度（Step 1激活）

#### 2. **template-production.html** - 生产开始
- 预计完成时间
- 产品列表（三列：名称+规格+数量）
- 无图片
- 3步骤进度（Step 1完成，Step 2激活）

#### 3. **template-shipped.html** - 订单发货
- 运输信息表格（3列：Carrier/Tracking/Delivery）
- Track Here按钮
- Shipping List表格（2列均分）
- 地址信息
- 3步骤进度（全部完成）

#### 4. **template-inviteComment.html** - 邀请评论
- 简洁内容
- Review on Trustpilot按钮（绿色 `#00b77f`）
- Trustpilot链接
- Footer无背景色（黑色文字）

#### 5. **template-error.html** - 支付失败
- 提示信息（12px正文）
- What to do next列表
- View this order按钮
- Order Total斜体加粗

#### 6. **template-resetPassword.html** - 重置密码
- 验证码大字显示（40px）
- 简短说明（18px）
- 蓝色Footer

#### 7. **template-welcome.html** - 欢迎注册
- 用户信息（用户名、邮箱、Dashboard链接）
- Get Instant Quote按钮
- How it works步骤

#### 8. **template-newCustomer-InternalNote.html** - 内部通知
- 简洁提示
- 客户信息列表
- 用于团队内部

---

### 四、关键CSS类规范

#### 通用类
```css
.logo { text-align: center; margin-bottom: 10px; }
.container { max-width: 700px; padding: 30px 20px 0 20px; }
.title { font-size: 40px; text-align: center; }
.order-number { color: #38761d; font-size: 18px; }
.divider { border-top: 1px solid #d4d4d4; margin: 20px 0; }
```

#### 按钮类
```css
.view-button / .track-button { 
  background: #0060fe; 
  padding: 5px 30px; 
  font-size: 18px; 
}
.review-button { background: #00b77f; }
```

#### Footer类
```css
.footer { 
  background: #0060fe; 
  padding: 10px 30px; 
  margin: 15px -20px 0 -20px; 
}
.footer-bottom { 
  max-width: 700px; 
  text-align: center; 
}
```

---

### 五、开发注意事项

1. **不要添加额外的边框或分割线**（除非明确需要）
2. **手机端不添加新的视觉元素**，仅调整布局
3. **按钮在手机端保持原宽度**，不要变全宽
4. **ProtoTi链接**：`https://app.prototi.com`
5. **联系方式**：
   - Email: `hello@prototi.com`
   - WhatsApp: `+8618126397112`
6. **所有链接去掉下划线**（`.footer-bottom a`除外）
7. **使用inline style时放在CSS类中管理**

---

### 六、实现Prompt示例

```
创建ProtoTi邮件模板，要求：
1. 最大宽度700px，灰色背景，白色容器
2. Logo 70px高度，居中
3. 主标题40px，黑色粗体，居中
4. Container padding: 30px 20px 0（底部为0）
5. 蓝色Footer（#0060fe）使用负margin延伸到边缘
6. 响应式设计（≤600px）：多列变单列，产品信息60%宽居中
7. 颜色：绿色#38761d（订单号/步骤），灰色#878787（正文）
8. 分割线：#d4d4d4，margin: 20px 0
9. Footer底部包含ProtoTi链接和公司介绍
10. 所有模板风格统一，参考已有模板样式
```

这套规范确保了所有邮件模板的一致性和专业性！