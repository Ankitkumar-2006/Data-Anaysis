import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

sns.set()

df = pd.read_csv("Methane.csv", skiprows=4)

df = df.drop(columns=["Indicator Name", "Indicator Code"], errors='ignore')

df = df.melt(
    id_vars=["Country Name", "Country Code"],
    var_name="Year",
    value_name="Emission"
)

df = df.dropna()
df = df[df["Year"].str.isnumeric()]
df["Year"] = df["Year"].astype(int)

df = df[df["Country Code"].str.match("^[A-Z]{3}$")]

remove_words = [
    "income", "World", "IDA", "IBRD", "Euro",
    "Asia", "Africa", "Arab", "OECD",
    "dividend", "Latin", "Caribbean",
    "Pacific", "Europe", "North America"
]

for w in remove_words:
    df = df[~df["Country Name"].str.contains(w, case=False, na=False)]

print(df["Country Name"].unique()[:15])

trend = df.groupby("Year")["Emission"].mean()

plt.figure(figsize=(8,5))
plt.plot(trend.index, trend.values)
plt.title("Global Methane Trend")
plt.xlabel("Year")
plt.ylabel("Emission")
plt.show()

latest = df[df["Year"] == df["Year"].max()]
top = latest.sort_values(by="Emission", ascending=False).head(8)

plt.figure(figsize=(8,5))
sns.barplot(x="Emission", y="Country Name", data=top)
plt.title("Top Methane Countries")
plt.show()

plt.figure(figsize=(8,5))
for c in ["India", "United States", "China", "Germany", "Japan"]:
    d = df[df["Country Name"] == c]
    plt.plot(d["Year"], d["Emission"], label=c)

plt.legend()
plt.title("Country Comparison")
plt.show()

heat = df[df["Country Name"].isin(top["Country Name"])]
pivot = heat.pivot(index="Country Name", columns="Year", values="Emission").fillna(0)

plt.figure(figsize=(10,6))
sns.heatmap(pivot, cmap="YlOrBr")
plt.title("Heatmap (Top Countries)")
plt.show()

plt.figure(figsize=(8,5))
sns.histplot(df["Emission"], bins=25)
plt.title("Emission Distribution")
plt.show()

growth = df.groupby("Year")["Emission"].mean().pct_change() * 100

plt.figure(figsize=(8,5))
plt.plot(growth.index, growth.values)
plt.title("Growth Rate (%)")
plt.xlabel("Year")
plt.ylabel("Growth %")
plt.show()

latest = df[df["Year"] == df["Year"].max()]
top5 = latest.sort_values(by="Emission", ascending=False).head(5)

plt.figure(figsize=(7,7))
plt.pie(top5["Emission"], labels=top5["Country Name"], autopct='%1.1f%%')
plt.title("Top 5 Countries Contribution")
plt.show()
