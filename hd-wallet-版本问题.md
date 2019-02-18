开始在使用 hd-wallet@8.0.4 时发现内部在调用fastxpub的时候没有计算出账户地址，在调用服务器接口 getAddressHistory 的时候参数项为空。
后改用 hd-wallet@7.14.3 可以正常使用