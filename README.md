<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>摇一摇跳转百度</title>
    <style>
        *{margin:0;padding:0;box-sizing:border-box;}
        body{background:#f5f5f5;}
        .container{width:100%;max-width:400px;margin:0 auto;padding:20px;text-align:center;}
        /* 图片样式：自适应+圆角 */
        #targetImg{width:90%;max-width:350px;margin:30px auto;display:block;border-radius:12px;box-shadow:0 2px 10px rgba(0,0,0,0.1);}
        /* 按钮样式：微信风格 */
        #authBtn{padding:14px 40px;background:#1AAD19;color:white;border:none;border-radius:25px;font-size:18px;font-weight:600;cursor:pointer;margin:20px 0;transition:background 0.3s;}
        #authBtn:active{background:#179b16;}
        #tip{color:#666;font-size:14px;margin-top:10px;line-height:1.6;}
        /* 加载中/失败提示 */
        .img-loading{color:#999;font-size:16px;margin:50px 0;}
    </style>
</head>
<body>
    <div class="container">
        <!-- 图片容器：加载中→显示图片→失败显示提示 -->
        <div id="imgContainer" class="img-loading">图片加载中...</div>
        <button id="authBtn">点击获取陀螺仪权限</button>
        <p id="tip">获取权限后摇一摇手机，立即跳转百度</p>
    </div>

    <script>
        const authBtn = document.getElementById('authBtn');
        const imgContainer = document.getElementById('imgContainer');
        let hasPermission = false;
        const baiduUrl = 'https://www.baidu.com'; // 目标跳转链接
        // 替换为你的图片链接（推荐上传到GitHub仓库获取稳定链接）
        const imgUrl = 'https://raw.githubusercontent.com/你的用户名/你的仓库名/main/images/你的图片.jpg';

        // 1. 预加载图片（避免白屏）
        const targetImg = new Image();
        targetImg.src = imgUrl;
        targetImg.alt = '展示图';
        targetImg.onload = () => {
            imgContainer.innerHTML = '';
            imgContainer.appendChild(targetImg);
        };
        targetImg.onerror = () => {
            imgContainer.textContent = '图片加载失败，请刷新重试';
        };

        // 2. 判断设备系统（适配微信）
        function judgeSystem() {
            const u = navigator.userAgent;
            return {
                isAndroid: u.indexOf('Android') > -1 || u.indexOf('Adr') > -1,
                isiOS: !!u.match(/i(^;)+;( U;)? CPU.+Mac OS X/),
                isWeChat: u.indexOf('MicroMessenger') > -1
            };
        }

        // 3. 摇一摇核心逻辑（优化灵敏度，避免误触发）
        function monitorShake() {
            let lastX = 0, lastY = 0, lastZ = 0;
            let lastTime = 0;
            const shakeThreshold = 20; // 灵敏度：20适合大多数手机，可调整
            const shakeInterval = 500; // 500ms内仅触发一次

            // 优先使用 devicemotion（微信更兼容）
            if (window.DeviceMotionEvent) {
                window.addEventListener('devicemotion', (e) => {
                    if (!hasPermission) return;
                    const now = new Date().getTime();
                    if (now - lastTime < shakeInterval) return;

                    const acceleration = e.accelerationIncludingGravity;
                    const x = acceleration.x;
                    const y = acceleration.y;
                    const z = acceleration.z;

                    // 计算加速度差值
                    const deltaX = Math.abs(x - lastX);
                    const deltaY = Math.abs(y - lastY);
                    const deltaZ = Math.abs(z - lastZ);

                    if (deltaX > shakeThreshold || deltaY > shakeThreshold || deltaZ > shakeThreshold) {
                        lastTime = now;
                        // 跳转百度（微信内置浏览器兼容）
                        window.location.href = baiduUrl;
                    }

                    lastX = x;
                    lastY = y;
                    lastZ = z;
                });
            } else {
                alert('当前设备不支持摇一摇功能');
            }
        }

        // 4. 申请陀螺仪/运动权限（适配微信+iOS/Android）
        authBtn.addEventListener('click', () => {
            const { isAndroid, isiOS, isWeChat } = judgeSystem();

            if (isiOS) {
                // iOS 13+ 必须主动申请权限，微信内需特殊处理
                if (window.DeviceMotionEvent.requestPermission) {
                    window.DeviceMotionEvent.requestPermission()
                        .then(state => {
                            if (state === 'granted') {
                                hasPermission = true;
                                alert('权限获取成功，摇一摇跳转～');
                                monitorShake();
                            } else {
                                alert('请在弹出的权限框中选择"允许"，否则无法使用摇一摇');
                            }
                        })
                        .catch(err => {
                            alert('权限申请失败，请退出微信重新扫码重试');
                            console.error(err);
                        });
                } else {
                    hasPermission = true;
                    monitorShake();
                }
            } else if (isAndroid) {
                // 安卓微信默认授权，直接监听
                hasPermission = true;
                alert('权限获取成功，摇一摇跳转～');
                monitorShake();
            } else {
                alert('当前设备暂不支持该功能');
            }
        });
    </script>
</body>
</html>
