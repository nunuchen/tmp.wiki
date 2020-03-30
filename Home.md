[原文](https://www.digitalocean.com/community/tutorials/how-to-install-docker-compose-on-ubuntu-18-04)

如何在Ubuntu 18.04上安裝Docker Compose
發表2018年7月9日 250.1k 觀看 DOCKER 
 68930a325bec611115077ff82a88ba57ce370372
由梅麗莎·安德森
成為作者
不使用Ubuntu 18.04嗎？選擇其他版本：
CentOS的7
Debian 9
Debian 10
Ubuntu 16.04
Ubuntu 14.04
自動化Docker
請求
自動重擊
請求
自動Ansible
請求
CentOS 8
請求
Debian 8
請求
查看全部
介紹

Docker是用於自動化Linux應用程序在軟件容器中的部署的出色工具，但是要充分利用Docker的潛力，應用程序的每個組件都應在自己的單獨容器中運行。對於具有許多組件的複雜應用程序，將所有容器編排在一起以一起啟動，通信和關閉可能很快變得很麻煩。

Docker社區提出了一個流行的解決方案，稱為Fig，它允許您使用單個YAML文件來編排所有Docker容器和配置。它變得如此流行，以至於Docker團隊決定基於Fig源（現在已棄用）來製作Docker Compose。Docker Compose使用戶能夠更輕鬆地協調Docker容器的過程，包括啟動，關閉和設置容器內鏈接和卷。

在本教程中，我們將向您展示如何安裝最新版本的Docker Compose，以幫助您管理多容器應用程序。

先決條件
要閱讀本文，您將需要具有以下內容的Ubuntu 18.04服務器：

一個使用sudo權限的非root用戶（與Ubuntu 18.04初始服務器設置介紹了如何設置此。）
Docker已按照如何在Ubuntu 18.04上安裝和使用Docker的步驟1 和步驟2中的說明進行安裝
一旦到位，您就可以繼續進行。

注意：即使前提條件提供了在Ubuntu 18.04上安裝Docker的說明，但只要安裝了Docker，docker本文中的命令就應在其他操作系統上運行。

第1步-安裝Docker Compose
儘管我們可以從官方Ubuntu存儲庫中安裝Docker Compose，但它比最新版本落後幾個次要版本，因此我們將從Docker的GitHub存儲庫中安裝Docker Compose。以下命令與“ 發行”頁面上的命令稍有不同。通過使用該-o標誌先指定輸出文件而不是重定向輸出，此語法避免了使用時遇到的權限被拒絕錯誤sudo。

我們將檢查當前版本，如有必要，請在下面的命令中對其進行更新：

sudo curl -L https://github.com/docker/compose/releases/download/1.21.2/docker-compose-`uname -s`-`uname -m` -o /usr/local/bin/docker-compose
接下來，我們將設置權限：

sudo chmod +x /usr/local/bin/docker-compose
然後，我們將通過檢查版本來驗證安裝是否成功：

docker-compose --version
這將打印出我們安裝的版本：

Output
docker-compose version 1.21.2, build a133471
現在我們已經安裝了Docker Compose，我們準備運行一個“ Hello World”示例。

第2步—使用Docker Compose運行容器
公用Docker註冊表Docker Hub包含一個Hello World映像，用於演示和測試。它說明了使用Docker Compose運行容器所需的最低配置：一個調用單個映像的YAML文件：

首先，我們將為YAML文件創建目錄並進入其中：

mkdir hello-world
cd hello-world
然後，我們將創建YAML文件：

nano docker-compose.yml
將以下內容放入文件中，保存文件，然後退出文本編輯器：

docker-compose.yml
my-test:
 image: hello-world
YAML文件中的第一行用作容器名稱的一部分。第二行指定用於創建容器的圖像。當我們運行命令時docker-compose up，它將根據我們指定的名稱查找本地圖像hello-world。有了這個，我們將保存並退出文件。

我們可以使用以下docker images命令在系統上手動查看圖像：

docker images
如果根本沒有本地圖像，則僅顯示列標題：

Output
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
現在，當仍在~/hello-world目錄中時，我們將執行以下命令：

docker-compose up
第一次運行該命令時，如果沒有名為的本地映像hello-world，則Docker Compose將從Docker Hub公共存儲庫中提取該映像：

Output
Pulling my-test (hello-world:latest)...
latest: Pulling from library/hello-world
c04b14da8d14: Downloading [==================================================>] c04b14da8d14: Extracting [==================================================>]  c04b14da8d14: Extracting [==================================================>]  c04b14da8d14: Pull complete
Digest: sha256:0256e8a36e2070f7bf2d0b0763dbabdd67798512411de4cdcf9431a1feb60fd9
Status: Downloaded newer image for hello-world:latest
. . .
拉出映像後，docker-compose創建一個容器，附加並運行hello程序，該程序又確認安裝似乎正在運行：

Output
. . .
Creating helloworld_my-test_1...
Attaching to helloworld_my-test_1
my-test_1 |
my-test_1 | Hello from Docker.
my-test_1 | This message shows that your installation appears to be working correctly.
my-test_1 |
. . .
然後，它打印出對其所做的解釋：

Output of docker-compose up
1. The Docker client contacted the Docker daemon.
2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
3. The Docker daemon created a new container from that image which runs the executable that produces the output you are currently reading.
4. The Docker daemon streamed that output to the Docker client, which sent it to your terminal.
Docker容器僅在命令處於活動狀態時才運行，因此一旦hello運行完成，容器就會停止。因此，當我們查看活動的進程時，將出現列標題，但由於該hello-world容器未運行，因此不會列出該容器。

docker ps
Output
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS                      PORTS               NAMES
通過使用-a顯示所有容器（不僅是活動容器）的標誌，我們可以看到下一步需要的容器信息：

docker ps -a
Output
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS                      PORTS               NAMES
06069fd5ca23        hello-world         "/hello"            35 minutes ago      Exited (0) 35 minutes ago                       drunk_payne
這將顯示完成容器後我們需要刪除的信息。

步驟3 —刪除圖像（可選）
為了避免使用不必要的磁盤空間，我們將刪除本地映像。為此，我們需要使用以下docker rm命令刪除所有引用該圖像的容器，然後是容器ID或名稱。下面，我們使用docker ps -a剛運行的命令中的容器ID 。確保替換容器的ID：

docker rm 06069fd5ca23
刪除所有引用該圖片的容器後，我們可以刪除該圖片：

docker rmi hello-world
結論
現在，我們已經安裝了Docker Compose，通過運行Hello World示例測試了安裝，並刪除了測試映像和容器。

雖然Hello World示例確認了我們的安裝，但是簡單的配置並未顯示Docker Compose的主要優點之一-能夠同時上下移動一組Docker容器。要查看Docker Compose的強大功能，您可能想看看這個實際示例，如何在Ubuntu 16.04上使用Docker和Docker Compose配置連續集成測試環境 （注意：本文適用於Ubuntu 16.04，而不是18.04）。
