# Home Vault 物品收纳 · 到期提醒

记下东西放哪、什么时候到期。单个 HTML 文件的本地应用：
食品、药品、保修、订阅续费、证件，统一记在一个清单里，
到期前一眼看到，找东西时搜一下就知道在哪。

Where did I put the scissors? When does the medicine expire?
Home Vault is a single-file local app that tracks where things are
and when they expire. Data lives only in your browser.

## 在线试用 Try it

**Live demo:** https://shajiasz.github.io/home-vault/

或直接用浏览器打开 `index.html`。

## 功能 Features

- **收纳位置**：物品 + 放在哪，搜索名称或位置都能找到
- **到期提醒**：已过期 / 7 天内 / 30 天内分级标红标黄，顶部统计
- **分类**：食品、药品、日用品、保修、订阅续费、证件、其他
- **排序**：按到期日（默认，最急的在最上面）、名称、位置
- **备份**：一键导出/导入 JSON，换设备不丢数据
- **隐私**：数据只存浏览器 localStorage，不上传、不注册、无追踪
- 手机友好，示例数据一键载入先体验

## 为什么做这个 Why

重型自托管库存系统要装服务器、配数据库，普通家庭用不起来；
手机备忘录记位置又没法按到期日排序提醒。Home Vault 就一个文件，
打开就能用，数据在自己手里。

## 注意 Notes

- 数据在浏览器本地：清除浏览器数据会丢失，请定期导出备份
- 到期提醒是打开页面时显示的，不会在后台推送通知

## License

MIT — see [LICENSE](LICENSE).
