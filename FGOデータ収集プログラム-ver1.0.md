import requests
from bs4 import BeautifulSoup
import json

import re
import copy

import datetime
import time

def main():
    # 鯖詳細ページ           "https://appmedia.jp/fategrandorder/[ポスト番号]"
    # 鯖詳細ページのURLが載っているページ"https://appmedia.jp/fategrandorder/3569536"
    def getSuffixNumberFromURL_urlListWebPage(url_urlListWebPage: str, cssSelector_urlList: str) -> list:
        """関数名   ：getURLText                                           """
        """第一引数 ：url_urlListWebPage  取得したいサイトのURL            """
        """第二引数 ：cssSelector_urlList 抽出したいテキストのcssセレクター"""
        """戻り値   ：suffixList          抽出したURLのリスト              """
        """処理概要--------------------------------------------------------"""
        """WebページからURLの一覧を取り出しさらにポスト番号を抽出する      """

        site_data = requests.get(url_urlListWebPage)
        soup = BeautifulSoup(site_data.text, "html.parser")
        elems = soup.select(cssSelector_urlList)

        urlList = [elem.get("href") for elem in elems if elem.get("href") != ""]

        suffixList = list()
        for url in urlList:
            suffixList.append(url.split("/")[-1])

        return suffixList    

    url_urlListWebPage_servantInfoWebPage = r"https://appmedia.jp/fategrandorder/3569536"

    list_servant = list()

    list_suffixNumber_servantInfoWebPage = getSuffixNumberFromURL_urlListWebPage(url_urlListWebPage_servantInfoWebPage, "#post-3569536 > article > div.post-content > table.servant_table.pa2 > tbody > tr > td:nth-child(1) > a")#suffix-3569536 > article > div.suffix-content > table.servant_table.pa2 > tbody > tr > td:nth-child(1) > a

    time_base = datetime.datetime.now()
    time_now = datetime.datetime.now()

    for suffixNumber_servantInfoWebPage in list_suffixNumber_servantInfoWebPage:
        # if suffixNumber_servantInfoWebPage != "85102" and suffixNumber_servantInfoWebPage != 85102:
        #     continue

        servant = Servant(suffixNumber_servantInfoWebPage)
        list_servant.append(servant)

        servant.time_elapsed = (datetime.datetime.now() - time_now).total_seconds()
        print("{}騎目：{}秒".format(len(list_servant), (datetime.datetime.now() - time_now).total_seconds()))

        time_now = datetime.datetime.now()

        print("総経過時間：{}秒".format((time_now - time_base).total_seconds()))
        if len(list_servant) >= 20:
            pass

    dict_output = {
        "鯖情報":{
            "名前":saba.name, 
            "レア":saba.rare, 
            "クラス":saba.vesselClass, 
            "スキル1":{
                "スキル名":saba.skill1.name, 
                "スキル効果":saba.skill1.effect_text, 
            },
            "スキル2":{
                "スキル名":saba.skill2.name, 
                "スキル効果":saba.skill2.effect_text, 
            },
            "スキル3":{
                "スキル名":saba.skill3.name, 
                "スキル効果":saba.skill3.effect_text, 
            },
            "経過時間":"{}:{}".format(int(saba.time_elapsed) // 60, int(saba.time_elapsed) % 60)
        } for saba in list_servant
    }

    dict_output.setdefault("総経過時間", time.strftime("%H:%M:%S", time.gmtime(sum([saba.time_elapsed for saba in list_servant]))))

    with open(r"C:\Users\yutaka.sugibaba\Desktop\Python\新しいフォルダー\PythonFGO鯖Data\servant_data.json", "w", encoding="shift_jis") as ofp:
            json.dump(dict_output, ofp, indent = 4, ensure_ascii = False)

def formatingServantData(list_servant):
    pass

class Servant():
    __slots__ = (
        "_rare_cssSelector", 
        "_name_cssSelector", 
        "_vesselClass_cssSelector", 
        "_maxHP_cssSelector", "_maxAtk_cssSelector", 
        "_lv100_HP_cssSelector", "_lv100_Atk_cssSelector", 
        "_lv120_HP_cssSelector", "_lv120_Atk_cssSelector",
        "_characteristic_cssSelector", 
        "_skill1_selectorIndex", "_skill2_selectorIndex", "_skill3_selectorIndex", 
        "_skill1_strongStatus_selectorIndex", "_skill2_strongStatus_selectorIndex", "_skill3_strongStatus_selectorIndex", 
        "_characteristic_selectorIndex", 
        "_rare", "_name", "_vesselClass",
        "_maxHP", "_maxAtk", "_lv100_HP", "_lv100_Atk", "_lv120_HP", "_lv120_Atk", 
         "_phantasm", "_phantasm_retrofit", 
        "_skill1", "_skill2", "_skill3", 
        "_characteristic",
        "time_elapsed"
    )


    LIST_VESSELCLASS = ["セイバー","アーチャー","ランサー","キャスター","ライダー","アサシン","バーサーカー","ルーラー","アヴェンジャー","ムーンキャンサー","アルターエゴ","フォーリナー","プリテンダー","シールダー","ビースト"]

    url_servantInfoWebPage = r"https://appmedia.jp/fategrandorder/{}"


    def __init__(self, suffixNumber_servantInfoWebPage):
        urlAndSuffix_servantInfoWebPage = Servant.url_servantInfoWebPage.format(suffixNumber_servantInfoWebPage)

        self._rare_cssSelector = "#basic_data1 > table > tbody > tr:nth-child(1) > th > div:nth-child(1)"
        self._name_cssSelector = "#basic_data1 > table > tbody > tr:nth-child(1) > th > div:nth-child(2)".format(suffixNumber_servantInfoWebPage)#post-{} > article > div.entry-header > h1
        self._vesselClass_cssSelector = "#basic_data1 > table > tbody > tr:nth-child(1) > th > div:nth-child(1)"
        self._maxHP_cssSelector = "#basic_data1 > table > tbody > tr:nth-child(3) > td"
        self._maxAtk_cssSelector = "#basic_data1 > table > tbody > tr:nth-child(3) > td"
        self._lv100_HP_cssSelector = "#basic_data1 > table > tbody > tr:nth-child(4) > td"
        self._lv100_Atk_cssSelector = "#basic_data1 > table > tbody > tr:nth-child(4) > td"
        self._lv120_HP_cssSelector = "#basic_data1 > table > tbody > tr:nth-child(5) > td"
        self._lv120_Atk_cssSelector = "#basic_data1 > table > tbody > tr:nth-child(5) > td"
        self._characteristic_cssSelector = "#basic_data1 > table > tbody > tr:nth-child({}) > td"

        self._skill1_selectorIndex = 22
        self._skill2_selectorIndex = 24
        self._skill3_selectorIndex = 26

        self._skill1_strongStatus_selectorIndex = 7
        self._skill2_strongStatus_selectorIndex = 8
        self._skill3_strongStatus_selectorIndex = 9

        self._characteristic_selectorIndex = 13

        self._rare = self.readRare(urlAndSuffix_servantInfoWebPage)
        self._name = self.readName(urlAndSuffix_servantInfoWebPage)
        self._vesselClass = self.readVesselClass(urlAndSuffix_servantInfoWebPage)
        self._maxHP = self.readMaxHP(urlAndSuffix_servantInfoWebPage)
        self._maxAtk = self.readMaxAtk(urlAndSuffix_servantInfoWebPage)
        self._lv100_HP = self.readLv100_HP(urlAndSuffix_servantInfoWebPage)
        self._lv100_Atk = self.readLv100_Atk(urlAndSuffix_servantInfoWebPage)
        self._lv120_HP = self.readLv120_HP(urlAndSuffix_servantInfoWebPage)
        self._lv120_Atk = self.readLv120_Atk(urlAndSuffix_servantInfoWebPage)
        self._phantasm = self.readPhantasm(urlAndSuffix_servantInfoWebPage)
        self._phantasm_retrofit = self.readPhantasm_retrofit(urlAndSuffix_servantInfoWebPage)
        self._skill1, self._skill2, self._skill3= self.readSkill1(urlAndSuffix_servantInfoWebPage)
        self._characteristic = self.readCharacteristic(urlAndSuffix_servantInfoWebPage)

        pass

    @property
    def rare_cssSelector(self): return self._rare_cssSelector

    @property
    def name_cssSelector(self): return self._name_cssSelector

    @property
    def vesselClass_cssSelector(self): return self._vesselClass_cssSelector

    @property
    def maxHP_cssSelector(self): return self._maxHP_cssSelector

    @property
    def maxAtk_cssSelector(self): return self._maxAtk_cssSelector

    @property
    def Lv100_HP_cssSelector(self): return self._lv100_HP_cssSelector

    @property
    def Lv100_Atk_cssSelector(self): return self._lv100_Atk_cssSelector

    @property
    def Lv120_HP_cssSelector(self): return self._lv120_HP_cssSelector

    @property
    def Lv120_Atk_cssSelector(self): return self._lv120_Atk_cssSelector

    @property
    def characteristic_cssSelector(self): return self._characteristic_cssSelector

    @property
    def skill1_selectorIndex(self): return self._skill1_selectorIndex

    @property
    def skill2_selectorIndex(self): return self._skill2_selectorIndex

    @property
    def skill3_selectorIndex(self): return self._skill3_selectorIndex

    @property
    def skill1_strongStatus_selectorIndex(self): return self._skill1_strongStatus_selectorIndex

    @property
    def skill2_strongStatus_selectorIndex(self): return self._skill2_strongStatus_selectorIndex

    @property
    def skill3_strongStatus_selectorIndex(self): return self._skill3_strongStatus_selectorIndex

    @property
    def characteristic_selectorIndex(self): return self._characteristic_selectorIndex

    @property
    def rare(self): return self._rare

    @property
    def name(self): return self._name

    @property
    def vesselClass(self): return self._vesselClass

    @property
    def maxHP(self): return self._maxHP

    @property
    def maxAtk(self): return self._maxAtk

    @property
    def Lv100_HP(self): return self._lv100_HP

    @property
    def Lv100_Atk(self): return self._lv100_Atk

    @property
    def Lv120_HP(self): return self._lv120_HP

    @property
    def Lv120_Atk(self): return self._lv120_Atk

    @property
    def phantasm(self): return self._phantasm

    @property
    def phantasm_retrofit(self): return self._phantasm_retrofit

    @property
    def skill1(self): return self._skill1

    @property
    def skill2(self): return self._skill2

    @property
    def skill3(self): return self._skill3

    @property
    def characteristic(self): return self._characteristic

    @rare_cssSelector.setter
    def rare_cssSelector(self, rare_cssSelector_value): self._rare_cssSelector = rare_cssSelector_value

    @name_cssSelector.setter
    def name_cssSelector(self, name_cssSelector_value): self._name_cssSelector = name_cssSelector_value

    @vesselClass_cssSelector.setter
    def vesselClass_cssSelector(self, vesselClass_cssSelector_value): self._vesselClass_cssSelector = vesselClass_cssSelector_value

    @maxHP_cssSelector.setter
    def maxHP_cssSelector(self, maxHP_cssSelector_value): self._maxHP_cssSelector = maxHP_cssSelector_value

    @maxAtk_cssSelector.setter
    def maxAtk_cssSelector(self, maxAtk_cssSelector_value): self._maxAtk_cssSelector = maxAtk_cssSelector_value

    @Lv100_HP_cssSelector.setter
    def Lv100_HP_cssSelector(self, Lv100_HP_cssSelector_value): self._lv100_HP_cssSelector = Lv100_HP_cssSelector_value

    @Lv100_Atk_cssSelector.setter
    def Lv100_Atk_cssSelector(self, Lv100_Atk_cssSelector_value): self._lv100_Atk_cssSelector = Lv100_Atk_cssSelector_value

    @Lv120_HP_cssSelector.setter
    def Lv120_HP_cssSelector(self, Lv120_HP_cssSelector_value): self._lv120_HP_cssSelector = Lv120_HP_cssSelector_value

    @Lv120_Atk_cssSelector.setter
    def Lv120_Atk_cssSelector(self, Lv120_Atk_cssSelector_value): self._lv120_Atk_cssSelector = Lv120_Atk_cssSelector_value

    @characteristic_cssSelector.setter
    def characteristic_cssSelector(self, characteristic_cssSelector_value): self._characteristic_cssSelector = characteristic_cssSelector_value

    @skill1_selectorIndex.setter
    def skill1_selectorIndex(self, skill1_selectorIndex_value): self._skill1_selectorIndex = skill1_selectorIndex_value

    @skill2_selectorIndex.setter
    def skill2_selectorIndex(self, skill2_selectorIndex_value): self._skill2_selectorIndex = skill2_selectorIndex_value

    @skill3_selectorIndex.setter
    def skill3_selectorIndex(self, skill3_selectorIndex_value): self._skill3_selectorIndex = skill3_selectorIndex_value

    @skill1_strongStatus_selectorIndex.setter
    def skill1_strongStatus_selectorIndex(self, skill1_strongStatus_selectorIndex_value): self._skill1_strongStatus_selectorIndex = skill1_strongStatus_selectorIndex_value

    @skill2_strongStatus_selectorIndex.setter
    def skill2_strongStatus_selectorIndex(self, skill2_strongStatus_selectorIndex_value): self._skill2_strongStatus_selectorIndex = skill2_strongStatus_selectorIndex_value

    @skill3_strongStatus_selectorIndex.setter
    def skill3_strongStatus_selectorIndex(self, skill3_strongStatus_selectorIndex_value): self._skill3_strongStatus_selectorIndex = skill3_strongStatus_selectorIndex_value

    @characteristic_selectorIndex.setter
    def characteristic_selectorIndex(self, characteristic_selectorIndex_value): self._characteristic_selectorIndex = characteristic_selectorIndex_value

    @rare.setter
    def rare(self, rare_value): self._rare = rare_value

    @name.setter
    def name(self, name_value): self._name = name_value

    @vesselClass.setter
    def vesselClass(self, vesselClass_value): self._vesselClass = vesselClass_value

    @maxHP.setter
    def maxHP(self, maxHP_value): self._maxHP = maxHP_value

    @maxAtk.setter
    def maxAtk(self, maxAtk_value): self._maxAtk = maxAtk_value

    @Lv100_HP.setter
    def Lv100_HP(self, Lv100_HP_value): self._lv100_HP = Lv100_HP_value

    @Lv100_Atk.setter
    def Lv100_Atk(self, Lv100_Atk_value): self._lv100_Atk = Lv100_Atk_value

    @Lv120_HP.setter
    def Lv120_HP(self, Lv120_HP_value): self._lv120_HP = Lv120_HP_value

    @Lv120_Atk.setter
    def Lv120_Atk(self, Lv120_Atk_value): self._lv120_Atk = Lv120_Atk_value

    @phantasm.setter
    def phantasm(self, phantasm_value): self._phantasm = phantasm_value

    @phantasm_retrofit.setter
    def phantasm_retrofit(self, phantasm_retrofit_value): self._phantasm_retrofit = phantasm_retrofit_value

    @skill1.setter
    def skill1(self, skill1,_value): self._skill1 = skill1,_value

    @skill2.setter
    def skill2(self, skill2,_value): self._skill2 = skill2,_value

    @skill3.setter
    def skill3(self, skill3_value): self._skill3 = skill3_value

    @characteristic.setter
    def characteristic(self, characteristic_value): self._characteristic = characteristic_value

    def readRare(self, urlAndSuffix_servantInfoWebPage):
        webText_rare = getWebText(urlAndSuffix_servantInfoWebPage, self._rare_cssSelector)

        webTextBuff_rare = webText_rare[0].replace("\n\n", "\n").strip() # 余分な改行を削除

        rare = re.findall("[1-5]", webTextBuff_rare)

        if len(rare) != 1:
        
            rare = ["取得失敗",]

        return rare[0]

    def readName(self, urlAndSuffix_servantInfoWebPage):
        webText_name = getWebText(urlAndSuffix_servantInfoWebPage, self._name_cssSelector)

        webTextBuff_name = "".join(webText_name).replace("\n\n", "\n").strip() # 前後の改行を削除

        webTextBuff_name = re.sub("【[FＦ][GＧ][OＯ]】", "", webTextBuff_name)
        name = re.sub("のスキル[･・]宝具と評価", "", webTextBuff_name)

        return name

    def readVesselClass(self, urlAndSuffix_servantInfoWebPage):
        webText_vesselClass = getWebText(urlAndSuffix_servantInfoWebPage, self._vesselClass_cssSelector)

        vesselClass = webText_vesselClass[1].replace("\n\n", "\n").strip() # 余分な改行を削除

        if vesselClass not in Servant.LIST_VESSELCLASS:
            print("クラスデータが適切でないか処理に異常があります。")

        return vesselClass

    def readMaxHP(self, urlAndSuffix_servantInfoWebPage):
        webText_maxHP = getWebText(urlAndSuffix_servantInfoWebPage, self._maxHP_cssSelector)
        webTextBuff_maxHP = "".join(webText_maxHP).replace("\n", "").replace(" ", "")

        webTextBuff_maxHP = re.sub(r"[HＨ][PＰ][:：]", "", webTextBuff_maxHP)
        maxHP = re.sub(r"[/／][AＡ][TＴ][KＫ][:：][0-9|０-９]*", "", webTextBuff_maxHP)

        return maxHP

    def readMaxAtk(self, urlAndSuffix_servantInfoWebPage):
        webText_maxAtk = getWebText(urlAndSuffix_servantInfoWebPage, self._maxAtk_cssSelector)
        webTextBuff_maxAtk = "".join(webText_maxAtk).replace("\n", "").replace(" ", "")

        webTextBuff_maxAtk = re.sub(r"[HＨ][PＰ][:：][0-9|０-９]*", "", webTextBuff_maxAtk)
        maxAtk = re.sub(r"[/／][AＡ][TＴ][KＫ][:：]", "", webTextBuff_maxAtk)

        return maxAtk

    def readLv100_HP(self, urlAndSuffix_servantInfoWebPage):
        webText_lv100_HP = getWebText(urlAndSuffix_servantInfoWebPage, self._lv100_HP_cssSelector)
        webTextBuff_lv100_HP = "".join(webText_lv100_HP).replace("\n", "").replace(" ", "")

        webTextBuff_lv100_HP = re.sub(r"[HＨ][PＰ][:：]", "", webTextBuff_lv100_HP)
        lv100_HP = re.sub(r"[/／][AＡ][TＴ][KＫ][:：][0-9|０-９]*", "", webTextBuff_lv100_HP)

        return lv100_HP

    def readLv100_Atk(self, urlAndSuffix_servantInfoWebPage):
        webText_lv100_Atk = getWebText(urlAndSuffix_servantInfoWebPage, self._lv100_Atk_cssSelector)
        webTextBuff_lv100_Atk = "".join(webText_lv100_Atk).replace("\n", "").replace(" ", "")

        webTextBuff_lv100_Atk = re.sub(r"[HＨ][PＰ][:：][0-9|０-９]*", "", webTextBuff_lv100_Atk)
        lv100_Atk = re.sub(r"[/／][AＡ][TＴ][KＫ][:：]", "", webTextBuff_lv100_Atk)

        return lv100_Atk

    def readLv120_HP(self, urlAndSuffix_servantInfoWebPage):
        webText_lv120_HP = getWebText(urlAndSuffix_servantInfoWebPage, self._lv120_HP_cssSelector)
        webTextBuff_lv120_HP = "".join(webText_lv120_HP).replace("\n", "").replace(" ", "")

        webTextBuff_lv120_HP = re.sub(r"[HＨ][PＰ][:：]", "", webTextBuff_lv120_HP)
        lv120_HP = re.sub(r"[/／][AＡ][TＴ][KＫ][:：][0-9|０-９]*", "", webTextBuff_lv120_HP)

        return lv120_HP

    def readLv120_Atk(self, urlAndSuffix_servantInfoWebPage):
        webText_lv120_Atk = getWebText(urlAndSuffix_servantInfoWebPage, self._lv120_Atk_cssSelector)
        webTextBuff_lv120_Atk = "".join(webText_lv120_Atk).replace("\n", "").replace(" ", "")

        webTextBuff_lv120_Atk = re.sub(r"[HＨ][PＰ][:：][0-9|０-９]*", "", webTextBuff_lv120_Atk)
        lv120_Atk = re.sub(r"[/／][AＡ][TＴ][KＫ][:：]", "", webTextBuff_lv120_Atk)

        return lv120_Atk

    def readPhantasm(self, urlAndSuffix_servantInfoWebPage):
        phantasm = Phantasm(urlAndSuffix_servantInfoWebPage)

        return phantasm
    
    def readSkill1(self, urlAndSuffix_servantInfoWebPage):
        addSelectorIndex = 0
        if self._phantasm.range == "サポート":
            addSelectorIndex -= 6

        if self._phantasm.strongStatus == "済":
            addSelectorIndex += 1

        if self._phantasm_retrofit is not None:
            addSelectorIndex += 3

        skill1 = Skill(urlAndSuffix_servantInfoWebPage, self._skill1_selectorIndex + addSelectorIndex, self._skill1_strongStatus_selectorIndex)

        if skill1.strongStatus == "済":
            addSelectorIndex += 1

        skill2 = Skill(urlAndSuffix_servantInfoWebPage, self._skill2_selectorIndex + addSelectorIndex, self._skill2_strongStatus_selectorIndex)

        if skill2.strongStatus == "済":
            addSelectorIndex += 1

        skill3 = Skill(urlAndSuffix_servantInfoWebPage, self._skill3_selectorIndex + addSelectorIndex, self._skill3_strongStatus_selectorIndex)

        return skill1, skill2, skill3

    def readPhantasm_retrofit(self, urlAndSuffix_servantInfoWebPage):
        webText_retrofitServant = getWebText(urlAndSuffix_servantInfoWebPage, "#basic_data1 > table > tbody > tr:nth-child(7) > th")

        checkRetrofitServant = webText_retrofitServant[0].replace("\n", "").strip() # 余分な改行を削除

        if checkRetrofitServant != "換装宝具":
            result = None
        else:
            result = Phantasm(urlAndSuffix_servantInfoWebPage, phantasm_selectorIndex = 15, basedata_phantasm_selectorIndex = 7)

        return result

    def readCharacteristic(self, urlAndSuffix_servantInfoWebPage):
        addSelectorIndex = 0
        if self._phantasm_retrofit is not None:
            addSelectorIndex += 1

        webText_characteristic = getWebText(urlAndSuffix_servantInfoWebPage, self._characteristic_cssSelector.format(self._characteristic_selectorIndex + addSelectorIndex))

        webText_characteristic = [webText.replace("\n", "").strip() for webText in webText_characteristic]

        characteristic = [webText for webText in webText_characteristic if webText != "・" and webText != "･"] # 余分な改行を削除

        return characteristic

class Phantasm():
    __slots__ = (
        "_name_cssSelector", 
        "_reading_cssSelector", 
        "_strongStatus_cssSelector", 
        "_cardAttribute_cssSelector", 
        "_time_cssSelector", 
        "_effectText_cssSelector", 
        "_phantasmDetail_cssSelector", 
        "_name", "_reading", "_strongStatus", "_cardAttribute", "_time", "_effectText", "_range", "_magnification", "_effect"
    )

    def __init__(self, urlAndSuffix_servantInfoWebPage, phantasm_selectorIndex = 12, basedata_phantasm_selectorIndex = 6):
        self._name_cssSelector = "#fgo_servant_single > table:nth-child({}) > tbody > tr:nth-child(1) > td".format(phantasm_selectorIndex)
        self._reading_cssSelector = "#fgo_servant_single > table:nth-child({}) > tbody > tr:nth-child(1) > td".format(phantasm_selectorIndex)
        self._strongStatus_cssSelector = "#basic_data1 > table > tbody > tr:nth-child(6) > th".format(basedata_phantasm_selectorIndex)
        self._cardAttribute_cssSelector = "#fgo_servant_single > table:nth-child({}) > tbody > tr:nth-child(2) > td".format(phantasm_selectorIndex)
        self._time_cssSelector = "#fgo_servant_single > table:nth-child({}) > tbody > tr:nth-child(3) > td".format(phantasm_selectorIndex)
        self._effectText_cssSelector = "#fgo_servant_single > table:nth-child({}) > tbody > tr:nth-child(4) > td".format(phantasm_selectorIndex)
        self._phantasmDetail_cssSelector = "#fgo_servant_single > table:nth-child({}) > tbody".format(phantasm_selectorIndex + 1)# > tr:nth-child(2)
        self._name = self.readName(urlAndSuffix_servantInfoWebPage)
        self._reading = self.readReading(urlAndSuffix_servantInfoWebPage)
        self._strongStatus = self.readStrongStatus(urlAndSuffix_servantInfoWebPage)
        self._cardAttribute = self.readCardAttribute(urlAndSuffix_servantInfoWebPage)
        self._time = self.readTime(urlAndSuffix_servantInfoWebPage)
        self._effectText = self.readEffectText(urlAndSuffix_servantInfoWebPage)
        self._range = ""
        self._magnification = self.readMagnification(urlAndSuffix_servantInfoWebPage)
        # self._effect = self.readEffect(urlAndSuffix_servantInfoWebPage)

    @property
    def name_cssSelector(self): return self._name_cssSelector

    @property
    def reading_cssSelector(self): return self._reading_cssSelector

    @property
    def strongStatus_cssSelector(self): return self._strongStatus_cssSelector

    @property
    def cardAttribute_cssSelector(self): return self._cardAttribute_cssSelector

    @property
    def time_cssSelector(self): return self._time_cssSelector

    @property
    def effectText_cssSelector(self): return self._effectText_cssSelector

    @property
    def phantasmDetail_cssSelector(self): return self._phantasmDetail_cssSelector

    @property
    def name(self): return self._name

    @property
    def reading(self): return self._reading

    @property
    def strongStatus(self): return self._strongStatus

    @property
    def cardAttribute(self): return self._cardAttribute

    @property
    def time(self): return self._time

    @property
    def effectText(self): return self._effectText

    @property
    def range(self): return self._range

    @property
    def magnification(self): return self._magnification

    @property
    def effect(self): return self._effect

    @name_cssSelector.setter
    def name_cssSelector(self, name_cssSelector_value): self._name_cssSelector = name_cssSelector_value

    @reading_cssSelector.setter
    def reading_cssSelector(self, reading_cssSelector_value): self._reading_cssSelector = reading_cssSelector_value

    @strongStatus_cssSelector.setter
    def strongStatus_cssSelector(self, strongStatus_cssSelector_value): self._strongStatus_cssSelector = strongStatus_cssSelector_value

    @cardAttribute_cssSelector.setter
    def cardAttribute_cssSelector(self, cardAttribute_cssSelector_value): self._cardAttribute_cssSelector = cardAttribute_cssSelector_value

    @time_cssSelector.setter
    def time_cssSelector(self, time_cssSelector_value): self._time_cssSelector = time_cssSelector_value

    @effectText_cssSelector.setter
    def effectText_cssSelector(self, effectText_cssSelector_value): self._effectText_cssSelector = effectText_cssSelector_value

    @phantasmDetail_cssSelector.setter
    def phantasmDetail_cssSelector(self, phantasmDetail_cssSelector_value): self._phantasmDetail_cssSelector = phantasmDetail_cssSelector_value

    @name.setter
    def name(self, name_value): self._name = name_value

    @reading.setter
    def reading(self, reading_value): self._reading = reading_value

    @strongStatus.setter
    def strongStatus(self, strongStatus_value): self._strongStatus = strongStatus_value

    @cardAttribute.setter
    def cardAttribute(self, cardAttribute_value): self._cardAttribute = cardAttribute_value

    @time.setter
    def time(self, time_value): self._time = time_value

    @effectText.setter
    def effectText(self, effectText_value): self._effectText = effectText_value

    @range.setter
    def range(self, range_value): self._range = range_value

    @magnification.setter
    def magnification(self, magnification_value): self._magnification = magnification_value

    @effect.setter
    def effect(self, effect_value): self._effect = effect_value

    def readName(self, urlAndSuffix_servantInfoWebPage):
        webText_name = getWebText(urlAndSuffix_servantInfoWebPage, self._name_cssSelector)

        name = webText_name[0].replace("\n", "").strip() # 余分な改行を削除

        return name

    def readReading(self, urlAndSuffix_servantInfoWebPage):
        webText_reading = getWebText(urlAndSuffix_servantInfoWebPage, self._reading_cssSelector)

        reding = webText_reading[1].replace("\n", "").strip() # 余分な改行を削除

        return reding

    def readStrongStatus(self, urlAndSuffix_servantInfoWebPage):
        webText_strongStatus = getWebText(urlAndSuffix_servantInfoWebPage, self._strongStatus_cssSelector)

        checkStrong = "".join(webText_strongStatus).replace("\n", "").strip() # 余分な改行を削除

        if "強化済" in checkStrong:
            result = "済"
        else:
            result = "未"

        return result

    def readCardAttribute(self, urlAndSuffix_servantInfoWebPage):
        webText_cardAttribute = getWebText(urlAndSuffix_servantInfoWebPage, self._cardAttribute_cssSelector)

        cardAttribute = webText_cardAttribute[0].replace("\n", "").strip() # 余分な改行を削除

        return cardAttribute

    def readTime(self, urlAndSuffix_servantInfoWebPage):
        webText_time = getWebText(urlAndSuffix_servantInfoWebPage, self._time_cssSelector)

        time = float(webText_time[0].replace("\n", "").strip()) # 余分な改行を削除

        return time

    def readMagnification(self, urlAndSuffix_servantInfoWebPage):
        webText_magnification = getWebText(urlAndSuffix_servantInfoWebPage, self._phantasmDetail_cssSelector)
        
        webText_magnification = [webText.replace("\n", "") for webText in webText_magnification]
        webText_magnification = [webText.replace(" ", "") for webText in webText_magnification]

        index_title_magnification = findIndex_list(webText_magnification, "宝具倍率")

        if index_title_magnification == -1:
            self._range = "サポート"
            return None

        webText_magnification = re.split("【[LＬ][vｖ][:：][1-5]】", webText_magnification[index_title_magnification + 1])

        webText_magnification = [float(webText) for webText in webText_magnification if webText != ""]

        return webText_magnification

    def readEffectText(self, urlAndSuffix_servantInfoWebPage):
        webText_effectText = getWebText(urlAndSuffix_servantInfoWebPage, self._effectText_cssSelector)

        effectText = "".join(webText_effectText).replace("\n", "").strip() # 余分な改行を削除

        # return effectText
        return re.split(r"(?=[&|\+])", effectText.replace(" ", ""))

    #スキルの抽出が困難　修正中
    def readEffect(self, urlAndSuffix_servantInfoWebPage):
        webText_effectText = getWebText(urlAndSuffix_servantInfoWebPage, "#basic_data1 > table > tbody > tr:nth-child(6) > td")

        del webText_effectText[0:4]

        webTextBuff_effectText = "".join([webText.replace("\n", "").strip() for webText in webText_effectText if webText.replace("\n", "").strip() != ""]) # 余分な改行を削除

        list_webTextBuff_effectText = re.split(r"(?=[&|\+])", effectText)
        
        range_effect = ["自身", "味方単体", "味方全体", "敵単体", "敵全体"]

        list_webTextBuff_effectText = [webTextBuff_effectText for webTextBuff_effectText in list_webTextBuff_effectText if re.match(r"強力な.*攻撃", webTextBuff_effectText)]

        pass



# Skillクラス作成中
class Skill():

    __slots__ = (
        "_name_cssSelector", "_CT_cssSelector", "_skill_cssSelector", "_strongStatus_cssSelector", "_effect_text_cssSelector", 
        "_name", "_CT_Lv1", "_CT_Lv6", "_CT_Lv10", "_strongStatus", "_effect_text", "_effect", 
    )

    def __init__(self, urlAndSuffix_servantInfoWebPage, skill_selectorIndex, skill_strongStatus_selectorIndex):
        self._name_cssSelector = "#fgo_servant_single > h4:nth-child({})".format(skill_selectorIndex - 1)
        self._CT_cssSelector = "#fgo_servant_single > h4:nth-child({})".format(skill_selectorIndex - 1)
        self._skill_cssSelector = "#fgo_servant_single > table:nth-child({}) > tbody".format(skill_selectorIndex)
        self._strongStatus_cssSelector = "#basic_data1 > table > tbody > tr:nth-child({}) > th".format(skill_strongStatus_selectorIndex)
        self._effect_text_cssSelector = self._skill_cssSelector + "> tr:nth-child(2) > td"
        self._name = self.readName(urlAndSuffix_servantInfoWebPage)
        self._CT_Lv1 = self.readCT(urlAndSuffix_servantInfoWebPage)
        self._CT_Lv6 = self._CT_Lv1 - 1
        self._CT_Lv10 = self._CT_Lv6 - 1
        self._strongStatus = self.readStrongStatus(urlAndSuffix_servantInfoWebPage)
        self._effect_text = self.readEffect_text(urlAndSuffix_servantInfoWebPage)
        self._effect = list()

    @property
    def skill_cssSelector(self): return self._skill_cssSelector

    @property
    def skill_strongStatus_cssSelector(self): return self._skill_strongStatus_cssSelector

    @property
    def name(self): return self._name

    @property
    def CT_Lv1(self): return self._CT_Lv1

    @property
    def CT_Lv6(self): return self._CT_Lv6

    @property
    def CT_Lv10(self): return self._CT_Lv10

    @property
    def strongStatus(self): return self._strongStatus

    @property
    def effect_text(self): return self._effect_text

    @property
    def effect(self): return self._effect

    @skill_cssSelector.setter
    def skill_cssSelector(self, skill_cssSelector_value): self._skill_cssSelector = skill_cssSelector_value

    @skill_strongStatus_cssSelector.setter
    def skill_strongStatus_cssSelector(self, skill_strongStatus_cssSelector_value): self._skill_strongStatus_cssSelector = skill_strongStatus_cssSelector_value

    @name.setter
    def name(self, name_value): self._name = name_value

    @CT_Lv1.setter
    def CT_Lv1(self, CT_Lv1_value): self._CT_Lv1 = CT_Lv1_value

    @CT_Lv6.setter
    def CT_Lv6(self, CT_Lv6_value): self._CT_Lv6 = CT_Lv6_value

    @CT_Lv10.setter
    def CT_Lv10(self, CT_Lv10_value): self._CT_Lv10 = CT_Lv10_value

    @strongStatus.setter
    def strongStatus(self, strongStatus_value): self._strongStatus = strongStatus_value

    @effect_text.setter
    def effect_text(self, effect_text_value): self._effect_text = effect_text_value

    @effect.setter
    def effect(self, effect_value): self._effect = effect_value

    def readName(self, urlAndSuffix_servantInfoWebPage):
        webText_name = getWebText(urlAndSuffix_servantInfoWebPage, self._name_cssSelector)

        webTextBuff_name = "".join(webText_name).replace("\n\n", "\n").strip() # 余分な改行を削除

        webTextBuff_name = re.sub("スキル[1-3][:：]", "", webTextBuff_name)
        webTextBuff_name = re.sub("【.*】", "", webTextBuff_name)
        name = re.sub("[(（][CＣ][TＴ][0-9]*→[0-9]*[)）]", "", webTextBuff_name).strip()

        return name

    def readCT(self, urlAndSuffix_servantInfoWebPage):
        webText_CT = getWebText(urlAndSuffix_servantInfoWebPage, self._name_cssSelector)

        webTextBuff_CT = "".join(webText_CT).replace("\n\n", "\n").strip() # 余分な改行を削除

        webTextBuff_CT = re.sub("スキル[1-3][:：].*[(（][CＣ][TＴ]", "", webTextBuff_CT)
        ct = int(re.sub("→[0-9]*[)）]", "", webTextBuff_CT))

        return ct

    def readStrongStatus(self, urlAndSuffix_servantInfoWebPage):
        webText_strongStatus = getWebText(urlAndSuffix_servantInfoWebPage, self._strongStatus_cssSelector)

        checkStrong = "".join(webText_strongStatus).replace("\n", "").strip() # 余分な改行を削除

        if "強化済" in checkStrong:
            result = "済"
        else:
            result = "未"

        return result

    def readEffect_text(self, urlAndSuffix_servantInfoWebPage):
        webText_effect_text = getWebText(urlAndSuffix_servantInfoWebPage, self._effect_text_cssSelector)

        effect_text = "".join(webText_effect_text).replace("\n", "").strip() # 余分な改行を削除

        # return effect_text
        return re.split(r"(?=[&|\+])", effect_text.replace(" ", ""))

# 効果詳細の抽出(テキストから最大値と最小値を抽出し間の数値は計算で求める)
# 効果範囲の抽出が厄介
class Effect():

    OC = "OC"
    LV = "LV"
    UNCHANGEABLE = "固定"
    
    __slots__ = ("_text", "_target", "_range", "_dependence", "_cardinal")

    def __init__(self, urlAndSuffix_servantInfoWebPage):
        self._text = ""
        self._target = ""
        self._range = ""
        self._dependence = ""
        self._cardinal = ""

    @property
    def text(self): return self._text

    @property
    def target(self): return self._target

    @property
    def range(self): return self._range

    @property
    def dependence(self): return self._dependence

    @property
    def cardinal(self): return self._cardinal

    @text.setter
    def text(self, text_value): self._text = text_value

    @target.setter
    def target(self, target_value): self._target = target_value

    @range.setter
    def range(self, range_value): self._range = range_value

    @dependence.setter
    def dependence(self, dependence_value): self._dependence = dependence_value

    @cardinal.setter
    def cardinal(self, cardinal_value): self._cardinal = cardinal_value


def getWebText(url: str, cssSelector: str) -> list:
    site_data = requests.get(url)

    soup = BeautifulSoup(site_data.text, "html.parser")

    elems = soup.select(cssSelector)

    List = elems[0].contents

    infoBuff = [info.text for info in List if info.text != "\n" and info.text != ""] # Tag型からタグを除いた文字を抽出

    return infoBuff

def findIndex_list(li, obj):
    if obj in li:
        result = li.index(obj)
    else:
        result = -1

    return result

main()
