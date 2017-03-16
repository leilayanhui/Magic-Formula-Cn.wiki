```
class Origin(db.Model):
'''原始数据表'''
    __tablename__ = 'origin'
    id = db.Column
    code(证券代码) = db.Column
    name(证券名称) = db.Column
    
    income1 = # 搜索 ProfitStatement，某只股票，归属于母公司所有者的净利润，20160331
    income2 = # 搜索 ProfitStatement，某只股票，归属于母公司所有者的净利润，20160630
    income3 = # 搜索 ProfitStatement，某只股票，归属于母公司所有者的净利润，20160930
    income4 = # 搜索 ProfitStatement，某只股票，归属于母公司所有者的净利润，20151231
    
    incometax1 = # 搜索 ProfitStatement，某只股票，所得税费用，20160331
    incometax2 = # 搜索 ProfitStatement，某只股票，所得税费用，20160630
    incometax3 = # 搜索 ProfitStatement，某只股票，所得税费用，20160930
    incometax4 = # 搜索 ProfitStatement，某只股票，所得税费用，20151231

    intExp1 = # 搜索 ProfitStatement，某只股票，利息支出，20160331
    intExp2 = # 搜索 ProfitStatement，某只股票，利息支出，20160630
    intExp3 = # 搜索 ProfitStatement，某只股票，利息支出，20160930
    intExp4 = # 搜索 ProfitStatement，某只股票，利息支出，20151231

    TEquityAttrP = # 搜索 BanlanceSheet，某只股票，归属于母公司股东权益合计，20160930

    intanAssets = # 搜索 BanlanceSheet，某只股票，无形资产，20160930

    goodwill = # 搜索 BanlanceSheet，某只股票，商誉，20160930

    totals = # 总股本，另找
    close = # 收盘价，另找
    marketValue = # 总市值，另找
```