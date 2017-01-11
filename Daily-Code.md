<code>
Jan 2nd : Actions

package PageObjects

import org.junit.Test
import org.openqa.selenium.By
import org.openqa.selenium.Keys
import org.openqa.selenium.WebElement
import org.openqa.selenium.interactions.Action
import org.openqa.selenium.interactions.Actions

import java.util.concurrent.TimeUnit

class Dummy extends PAGE_Base{
    @Test
    public void test() {
        driver.get("https://sketch.io/sketchpad/")
        WebElement smiley=driver.findElement(By.xpath("//*/div[2]/div[1]/div[2]/span[4]"))
        /*
           click()
           click(webelement)
           clickAndHold()
           clickAndHold(pig)
         */
        smiley.click()
        WebElement pig=driver.findElement(By.xpath("//*/span[20]/canvas"))
        WebElement canvas=driver.findElement(By.xpath("//*/div[2]/div[3]/div/div[2]/div[2]/canvas[3]"))
        Actions act=new Actions(driver);
        act.moveByOffset(pig.getLocation().x,pig.getLocation().y).clickAndHold().moveByOffset(canvas.getLocation().x+10,canvas.getLocation().y+50).click().moveByOffset(250,110).click().release().moveByOffset(250,100).click().perform()
        Thread.sleep(4000)
    }
}
</code>

1/10/2017

package PageObjects

import Setup.Constants
import Setup.DriverCreation
import junit.framework.TestCase
import org.junit.After
import org.junit.Before
import org.junit.Rule
import org.junit.Test
import org.junit.rules.TestName
import org.openqa.selenium.Alert
import org.openqa.selenium.By
import org.openqa.selenium.Cookie
import org.openqa.selenium.OutputType
import org.openqa.selenium.TakesScreenshot
import org.openqa.selenium.WebDriver
import org.openqa.selenium.WebElement
import org.openqa.selenium.chrome.ChromeDriver
import org.openqa.selenium.interactions.Actions
import org.openqa.selenium.io.FileHandler
import org.openqa.selenium.remote.DesiredCapabilities
import org.openqa.selenium.security.Credentials
import org.openqa.selenium.support.ui.ExpectedCondition
import org.openqa.selenium.support.ui.WebDriverWait

import java.util.concurrent.TimeUnit

class PAGE_Base {

     WebDriver driver

    @Rule
    public TestName name = new TestName();

    @Before
    public void openBrowser()
    {
        DesiredCapabilities cap=new DesiredCapabilities();
        cap.setCapability("acceptSSLCerts", false)
        cap.setCapability("takesScreenShot",true)
        driver=DriverCreation.getChromeDriver()
        driver.manage().window().maximize()

        driver.manage().timeouts().implicitlyWait(10,TimeUnit.SECONDS)
        driver.manage().timeouts().pageLoadTimeout(2,TimeUnit.MINUTES)
    }


    public void githubUrl()
    {
        driver.get("https://github.com/RajAsapu/Travel-Website-Automation/blob/master/Source/src/Setup/ConfigureCapabilities.groovy")

    }


    public void googleUrl()
    {
        driver.get("https://sites.google.com/a/chromium.org/chromedriver/capabilities")

    }


    public void switchWidnows()
    {
        driver.get("https://www.onlineandhrabank.net.in/")

        String window1=driver.getWindowHandle()
        String window2;
        driver.findElement(By.partialLinkText("Retail")).click()

        Set<String> windowList=driver.getWindowHandles()

        for(String temp: windowList)
        {
            if(!temp.equals(window1))
            {
                window2=temp
                driver.switchTo().frame(0)
                break
            }
        }
        driver.findElement(By.xpath("//*/table[1]/tbody/tr[2]/td[2]/b/a/img")).click()
        Thread.sleep(4000)
        println "Handle 1:"+window1
        println "Handle 2"+window2
    }


    public void switchFrames()
    {
        driver.get("http://www.echoecho.com/htmlframes08.htm")
        driver.switchTo().frame(0)

        List<WebElement> list=driver.findElements(By.tagName("*"))
        println "Frame 0"
        for(WebElement x:list)
        {
            println x.getTagName()+""+x.getAttribute("value")
        }

        driver.switchTo().defaultContent()
        driver.switchTo().frame(1)

        List<WebElement> listh=driver.findElements(By.tagName("*"))
        println "Frame 1"
        for(WebElement x:listh)
        {
            println x.getTagName()+""+x.getAttribute("value")
        }
        Alert alt=new Alert() {
            @Override
            void dismiss() {// Cancel button

            }

            @Override
            void accept() {//OK button

            }

            @Override
            String getText() {//Message alert
                return null
            }

            @Override
            void sendKeys(String keysToSend) {
                //

            }

            @Override
            void setCredentials(Credentials credentials) {

            }

            @Override
            void authenticateUsing(Credentials credentials) {

            }
        }


    }
    public void navigateMethods()
    {
        driver.navigate().to("https://www.google.com/")
        driver.navigate().to("https://www.facebook.com/")

        WebElement element = (new WebDriverWait(driver, 20)).until(new ExpectedCondition<WebElement>()
        {          @Override
                    public WebElement apply(WebDriver d)
                     {
                         return d.findElement(By.name("q"));
                     }
        });
        driver.navigate().back()
        Thread.sleep(3000)
        driver.navigate().forward()
        Thread.sleep(3000)
        driver.navigate().refresh()

    }

    @Test
    public void getCookie()
    {
        driver.get("https://www.google.com/")
        Thread.sleep(3000)
        Cookie[] ck=driver.manage().getCookies()

        File f=new File("C:\\Users\\asapu\\Desktop\\cookie.txt")
        f.deleteOnExit()
        f.createNewFile()
        FileWriter write=new FileWriter(f)
        BufferedWriter buff=new BufferedWriter(write)

        for(Cookie temp:ck)
        {
            buff.write(temp.getName()+";"+temp.getValue()+";"+temp.getDomain()+";"+temp.getPath()+";"+temp.getExpiry()+";"+temp.isSecure())
            break
        }

        buff.close()
        write.close()

        FileReader read=new FileReader(f)
        BufferedReader rbuff=new BufferedReader(read)

        String[] list=rbuff.readLine().split(";")

        Cookie addck=new Cookie(list[0],list[1],list[2],list[3],new Date(list[4]),Boolean.parseBoolean(list[5]))
        driver.manage().addCookie(addck)

        for(Cookie temp:driver.manage().getCookies())
        {
            println temp.toString()
        }

    }
    @After
    public void closeBrowser()
    {
        //TestCase case=new TestCase()
        File screenshot=((TakesScreenshot)driver).getScreenshotAs(OutputType.FILE)
        Date date=new Date()
        FileHandler.copy(screenshot,new File("C:\\Users\\asapu\\Desktop\\"+name.getMethodName()+".jpeg"))
        driver.close()
    }
}
