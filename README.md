import streamlit as st
import pandas as pd
import smtplib
from email.message import EmailMessage

smtp_server="smtp.gmail.com"
port=465
# sender_emil=st.secrets["email_address"]
# pas=st.secrets["pasword"]

st.sidebar.title("navigation")
st.sidebar.divider()
section=st.sidebar.radio('move',['about','exprience','skills','education','certificates','project','contact'])

col,col2=st.columns(2)

with col:
    st.image("download.png")


with col2:
    st.title("موسسه تحقیقات")
    st.subheader('نیشکر')

st.divider()
st.title("به وب سایت موسسه تحقیقات خوش امدید")


if section=='about':
    st.write('توضیحات مختصر در مورد موسسه')


elif section=="exprience":
    st.header('تجربه موسسه تحقیقات')
    with st.expander("کارهای که موسسه تحقیقات انجام داده"):
        st.write("کارهای انجام شده")


elif section=="skills":
    st.header('توانایی انجام چه کاری')
    with st.expander('توانایی انجام کار'):
        st.write('توانایی انجام این کارها')

elif section=='certificates':
    st.header("عکس های موفقیت موسسه تحقیقات")
    st.title('عکس مربوط به چیه')
    st.write('محل موفقیت')
    st.image("download.png")
    st.divider()
    st.title('عکس مربوط به چیه')
    st.write('محل موفقیت')
    st.image("download.png")
    st.divider()
    st.title('عکس مربوط به چیه')
    st.write('محل موفقیت')
    st.image("download.png")
    st.divider()
    st.title('عکس مربوط به چیه')
    st.write('محل موفقیت')
    st.image("download.png")
    st.divider()
    st.title('عکس مربوط به چیه')
    st.write('محل موفقیت')
    st.image("download.png")


elif section=="project":
    st.header('طرح  های انجام شده')
    st.write('توضیح در مورد طرح های انجام شده')
    st.image("download.png")
    st.divider()
    st.write('توضیح در مورد طرح های انجام شده')
    st.image("download.png")
    st.divider()
    st.write('توضیح در مورد طرح های انجام شده')
    st.image("download.png")
    st.divider()

elif section=="contact":
    with st.form('contact'):
        name=st.text_input("name:")
        emil=st.text_input("emil:")
        message=st.text_area('message:')
        btn=st.form_submit_button("send")

    if btn:
        msg=EmailMessage()
        msg["subject"]="conect from website"
        msg['from']=sender_emil
        msg['to']='ali.afravi.13@gmali.com'

        msg.add_alternative(f"""
        <h1>hello from{st.session_state.name}</h1>
        <p><b>contct this email:</b>{st.session_state.emil}</p>
        <p>this is message<br>{st.session_state.message}</p>


        """,subtype="html")

        with smtplib.SMTP_SSL(smtp_server,port) as server:
            server.login(sender_emil,pas)
            server.send_message(msg)
            st.success(f"tanks{st.session_state.name},i'll contactsoon")


# my_python
