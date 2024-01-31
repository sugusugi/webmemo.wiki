import requests
from bs4 import BeautifulSoup
import json

import re
import copy

import datetime
import time

def main():
    url_urlListWebPage_servantInfoWebPage = r"https://appmedia.jp/fategrandorder/3569536"

    url_servantInfoWebPage = r"https://appmedia.jp/fategrandorder/{}"

    list_servant = list()

    list_suffixNumber_servantInfoWebPage = getSuffixNumberFromURL_urlListWebPage(url_urlListWebPage_servantInfoWebPage, "#post-3569536 > article > div.post-content > table.servant_table.pa2 > tbody > tr > td:nth-child(1) > a")#suffix-3569536 > article > div.suffix-content > table.servant_table.pa2 > tbody > tr > td:nth-child(1) > a

    time_base = datetime.datetime.now()
    time_now = datetime.datetime.now()

    for index, suffixNumber_servantInfoWebPage in enumerate(list_suffixNumber_servantInfoWebPage):
        urlAndSuffix_servantInfoWebPage = url_servantInfoWebPage.format(suffixNumber_servantInfoWebPage)
        list_webText = getWebText(urlAndSuffix_servantInfoWebPage, "#basic_data1 > table > tbody")

        list_webText = [webText.replace(" ", "") for webText in list_webText]
        list_webText = [re.sub("\n{2,}", "\n", webText) for webText in list_webText]
        list_webText = [webText.strip() for webText in list_webText]

        list_servant.append({"レア・クラス":list_webText[0].split("\n")[0]})
        list_servant[index].setdefault("名前", "".join(list_webText[0].split("\n")[1:]))
        list_servant[index].update({webText.split("\n")[0]:"".join(webText.split("\n")[1:]) for webText in list_webText[1:]})

        print("{}騎目：{}秒".format(len(list_servant), (datetime.datetime.now() - time_now).total_seconds()))

        time_now = datetime.datetime.now()

        print("総経過時間：{}秒".format((time_now - time_base).total_seconds()))

        if len(list_servant) >= 1:
            break

    list_Servant = list()
    list_Servant.append([Servant(servant) for servant in list_servant])


    # with open(r"C:\Users\yutaka.sugibaba\Desktop\Python\新しいフォルダー\PythonFGO鯖Data\servant_data.json", "w") as ofp:
    #     json.dump(list_servant, ofp, indent = 4, ensure_ascii = False)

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

def getWebText(url: str, cssSelector: str) -> list:
    site_data = requests.get(url)

    soup = BeautifulSoup(site_data.text, "html.parser")

    elems = soup.select(cssSelector)

    List = elems[0].contents

    infoBuff = [info.text for info in List if info.text != "\n" and info.text != ""] # Tag型からタグを除いた文字を抽出

    return infoBuff

class Servant():
    __slots__ = (
        "_rare", "_name", "_vesselClass", 
        "_maxHP", "_maxAtk", "_lv100_HP", "_lv100_Atk", "_lv120_HP", "_lv120_Atk", 
        "_phantasm", "_phantasm_retrofit", 
        "_skill1", "_skill2", "_skill3", 
        "_characteristic", 
    )


    LIST_VESSELCLASS = ["セイバー","アーチャー","ランサー","キャスター","ライダー","アサシン","バーサーカー","ルーラー","アヴェンジャー","ムーンキャンサー","アルターエゴ","フォーリナー","プリテンダー","シールダー","ビースト"]

    url_servantInfoWebPage = r"https://appmedia.jp/fategrandorder/{}"


    def __init__(self, servant, suffixNumber_servantInfoWebPage = 0):
        urlAndSuffix_servantInfoWebPage = Servant.url_servantInfoWebPage.format(suffixNumber_servantInfoWebPage)

        # self._characteristic_selectorIndex = 13

        self._rare = None
        self._vesselClass = None
        self._name = servant["名前"]

        self._maxHP = None, 
        self._maxAtk = None
        self._lv120_HP = None
        self._lv120_Atk = None
        self._lv100_HP = None
        self._lv100_Atk = None

        self._phantasm = None

        result = self.initRareVesselClass(servant["レア・クラス"])
        if result == False:
            pass

        result = self.initMaxHPAtk(servant["ステータス"])
        if result == False:
            pass

        result = self.initLv100_HPAtk(servant["レベル100"])
        if result == False:
            pass

        result = self.initLv120_HPAtk(servant["レベル120"])
        if result == False:
            pass

        result = self.initPhantasm(servant)
        if result == False:
            pass

        self._phantasm_retrofit = None
        self._skill1, self._skill2, self._skill3 = None
        self._characteristic = None

        pass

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
    def lv100_HP(self): return self._lv100_HP

    @property
    def lv100_Atk(self): return self._lv100_Atk

    @property
    def lv120_HP(self): return self._lv120_HP

    @property
    def lv120_Atk(self): return self._lv120_Atk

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

    @lv100_HP.setter
    def lv100_HP(self, lv100_HP_value): self._lv100_HP = lv100_HP_value

    @lv100_Atk.setter
    def lv100_Atk(self, lv100_Atk_value): self._lv100_Atk = lv100_Atk_value

    @lv120_HP.setter
    def lv120_HP(self, lv120_HP_value): self._lv120_HP = lv120_HP_value

    @lv120_Atk.setter
    def lv120_Atk(self, lv120_Atk_value): self._lv120_Atk = lv120_Atk_value

    @phantasm.setter
    def phantasm(self, phantasm_value): self._phantasm = phantasm_value

    @phantasm_retrofit.setter
    def phantasm_retrofit(self, phantasm_retrofit_value): self._phantasm_retrofit = phantasm_retrofit_value

    @skill1.setter
    def skill1(self, skill1_value): self._skill1 = skill1_value

    @skill2.setter
    def skill2(self, skill2_value): self._skill2 = skill2_value

    @skill3.setter
    def skill3(self, skill3_value): self._skill3 = skill3_value

    @characteristic.setter
    def characteristic(self, characteristic_value): self._characteristic = characteristic_value

    def initRareVesselClass(self, text_servant):
        rare = re.search("[[1-5]|[１-５]]", text_servant).group() 
        if rare is None:
            return False
        self._rare = rare

        vesselClass = [VESSELCLASS for VESSELCLASS in Servant.LIST_VESSELCLASS if VESSELCLASS in text_servant]
        if len(vesselClass) != 1:
            return False
        self._vesselClass = vesselClass[0]

        return True

    def initMaxHPAtk(self, text_servant):
        hp, atk = self.getHPAtk(text_servant)
        self._maxHP = hp
        self._maxAtk = atk
        if hp is None:
            return False

        return True

    def initLv100_HPAtk(self, text_servant):
        hp, atk = self.getHPAtk(text_servant)
        self._lv100_HP = hp
        self._lv100_Atk = atk
        if hp is None:
            return False

        return True

    def initLv120_HPAtk(self, text_servant):
        hp, atk = self.getHPAtk(text_servant)
        self._lv120_HP = hp
        self._lv120_Atk = atk
        if hp is None:
            return False

        return True

    def getHPAtk(self, text_HPAtk):
        hpAtk = re.split("[/／]", text_HPAtk)
        if len(hpAtk) != 2:
            hp = None
            atk = None
        else:
            hp = re.sub("[HＨ][PＰ][:：]", "", hpAtk[0]) if re.match("[HＨ][PＰ][:：][[0-9]|[０-９]]+", hpAtk[0]) else None
            atk = re.sub("[AＡ][TＴ][KＫ][:：]", "", hpAtk[1]) if re.match("[AＡ][TＴ][KＫ][:：][[0-9]|[０-９]]+", hpAtk[1]) else None

        return hp, atk

    def initPhantasm(self, servant):
        dict_phantasm = {key: servant[key] for key in servant.keys() if "宝具" in key}
        if len(dict_phantasm) < 0 or len(dict_phantasm) > 2:
            return False

        dict_phantasm = {key: dict_phantasm[key] for key in dict_phantasm.keys() if "換装" not in key}
        if len(dict_phantasm) != 1:
            return False
        for key, value in dict_phantasm.items():
            phantasm_kind = key
            phantasm_text = value

        if "強化" in phantasm_kind:
            strongStatus = "済"
        else:
            strongStatus = "未"

        self._phantasm = Phantasm(phantasm_text, strongStatus)

        return True
        
class Phantasm():
    __slots__ = (
        "_name", "_reading", "_strongStatus", "_cardAttribute", "_time", "_effectText", "_range", "_magnification", "_effect"
    )

    def __init__(self, phantasm_text, strongStatus, suffixNumber_servantInfoWebPage = 0):
        self._name = None
        self._reading = None
        self._strongStatus = strongStatus
        self._cardAttribute = None
        self._time = None
        self._effectText = None
        self._range = None
        self._magnification = None

        result = self.initNameEffectTextRange(phantasm_text)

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

    def initNameEffectTextRange(self, phantasm_text):
        name = re.match("【.+】", phantasm_text).group()
        if name is None:
            return False

        self._name = name.replace("【", "").replace("】", "")

        self._effectText = phantasm_text.replace(name, "")

        pass




main()