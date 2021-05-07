Welcome to the i5ting-mac-init wiki!

- https://github.com/jorangreef/sudo-prompt
- shelljs exec path https://blog.adityasui.com/article/5cb02f73cc52e50c11cc8a8d && fix-paths
- Electron 渲染进程之间的通信 https://segmentfault.com/a/1190000009253100 

目前试下来，这个是比较好使的。

```js
// 在页面中
async function onClick(){
  const result = await window.ipcRenderer.invoke('my-invokable-ipc', 'ping')
  console.dir(result)
}

// electron main.js
ipcMain.handle('my-invokable-ipc', async (event, ...args) => {
  const result = await shell.exec('git').code
  return result
})
```

- 不需要electron-reloader的原因是，umijs已经内置了hot reload
- reactdesktop这个ui库很有趣
